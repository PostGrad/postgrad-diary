---
title: "The frontend build that took production offline"
description: "A production VM that was running but unreachable, a DHCP renewal that gave up for good, and the week of fixes that followed: a network self-heal, a memory cap, and moving the frontend build off the production box entirely"
pubDate: 2026-12-09
updatedDate: 2026-12-09
tags:
  - devops
  - linux
  - systemd
  - gcp
  - ci-cd
  - vite
  - incident
draft: false
---

One morning production stopped answering. Not slow, not erroring. Gone. Ping lost every packet, SSH timed out, HTTPS timed out. Staging, on the same cloud, in the same region, was perfectly happy.

This post is about what had actually happened, which took a while to see, and about everything I changed afterwards. The short version: a frontend build was running on the production VM, the network service on that VM timed out while renewing its DHCP lease, decided the interface had failed, and never tried again. An hour later the lease ran out and the machine quietly fell off the network.

## The setup

Production is a single small VM: 2 vCPUs, 3.9 GB of RAM, no swap. It runs the Node backend under pm2, Keycloak in a container, and nginx serving the frontend as static files. Until this week, a frontend deploy meant running a script on that same VM: `git pull`, `npm ci`, then a Vite build with a 2 GB heap. Back in November that build had already outgrown a 1.5 GB heap and died, so we had bumped it and lowered its priority with `nice`. That turned out to be a hint I should have taken more seriously.

## Running, but not there

The cloud console said the VM was running and using about 10% CPU. That part is measured by the hypervisor, so the machine definitely existed. But the monitoring agent inside it showed "No data" for memory and disk, and the network graph showed a trickle of bytes coming in and nothing going out.

My first guess was a hung guest: out of memory, full disk, kernel stuck. The serial console said otherwise. The OS was alive and chatty. Every few seconds an agent logged something like:

```
dial tcp 169.254.169.254:80: connect: network is unreachable
```

That address is the cloud metadata server. It is link-local and every VM on the platform can always reach it. "Connection timed out" would have meant something was dropping packets. "Network is unreachable" means the kernel had no route at all. The interface had lost its address.

A reset brought it back. Before clicking it I checked one thing that worried me: would the external IP change? It would not. On this platform an ephemeral external IP is only released when the VM is stopped or deleted. A reset is a power cycle and keeps it. Disks are untouched too. What you lose is RAM, and whatever had not been flushed.

## Finding the real cause

After the reset, the previous boot's journal told the story. The last healthy log line and the first "unreachable" error were close together, but the actual failure was an hour earlier:

```
systemd-networkd: ens4: Could not set DHCPv4 route: Connection timed out
systemd-networkd: ens4: Failed
```

That was in the middle of a frontend deploy. The repo had been fetched a few minutes before, and the build output was written a few minutes after.

Then it made sense:

| Time | What happened |
|---|---|
| T | Someone starts a frontend deploy on the production VM |
| T + 5 min | systemd-networkd renews the DHCP lease, the route update times out, the interface is marked `Failed` |
| T + 5 min to T + 64 min | Nothing visible. The old address and route are still on the interface |
| T + 64 min | The lease expires, the kernel removes the address, the VM falls off the network |
| T + 3 h | Reset, a fresh lease, back online |

Two things had to be true for this to turn into an outage.

The trigger was a timeout during the renewal. The build was eating most of the memory and CPU on a 2 vCPU box with no swap, and networkd's call into the kernel did not come back in time. I can't prove the build caused that exact timeout. There was no OOM kill and nothing in the kernel log. But the correlation is hard to ignore.

The real problem was what came next. The version of systemd on this VM does not retry a link it has marked as failed. One timeout, and the interface was abandoned until reboot. On this platform the DHCP lease lasts one hour, which is exactly why the site kept working for an hour after the failure and then died for no visible reason.

## Fix 1: the address should not expire on its own

systemd-networkd has an option for exactly this. With `KeepConfiguration=dhcp`, addresses and routes from DHCP are kept, and their lifetime is set to infinite. I added it as a drop-in next to the generated network config:

```ini
# /etc/systemd/network/10-netplan-all-en.network.d/override.conf
[Network]
KeepConfiguration=dhcp
```

Loading it needs a `networkctl reload`, which briefly touches the interface. On a production box you are SSHed into, "briefly touches the network" is the kind of sentence that makes your stomach drop, so I ran it detached with `systemd-run` and wrapped it in a rollback. Reload, wait 15 seconds, check the default route and the metadata server. If either check failed, delete the drop-in and reload again. It came back in under a second, and `ip addr` now shows `valid_lft forever` where it used to count down from 3600.

## Fix 2: if it fails anyway, heal it

Belt and braces. A one-minute systemd timer runs a tiny script: if the interface's setup state is `failed`, or there is no default route, run `networkctl reconfigure` and log a warning.

The first version logged three lines every minute: systemd's "Starting", "Deactivated" and "Finished" messages. That is about 4,300 lines a day of nothing. The journal is capped, so it can't fill the disk, but it would push out older history faster, and old history is exactly what found this bug. One line in the service fixed it:

```ini
[Service]
LogLevelMax=notice
```

Now a healthy run writes nothing, and a repair writes one warning. Each run costs about 24 ms of CPU, so roughly 35 seconds a day.

## While I was in there: memory

The incident made me look at what was actually using the RAM. Nothing was alarming right after the reset: about 1.3 GB used out of 3.9 GB. But one line stood out.

Keycloak was running with the image's default JVM settings, `MaxRAMPercentage=70`, and the container had no memory limit. That means the JVM was allowed a heap of about 2.7 GB on a 3.9 GB machine. It was using about 450 MB, and Java rarely hands memory back, so it would only ever grow.

The container had been started with a plain `docker run`, no compose file, so the only way to change it was to recreate it. I pulled everything out of `docker inspect` (env, port, volume, user, restart policy) into a script, stopped the old container and renamed it as a rollback, then started a new one with a heap cap and a container limit:

```bash
--env JAVA_OPTS_KC_HEAP="-Xms256m -Xmx768m" --memory 1g --memory-swap 1g
```

A live `docker update --memory 1g` alone would have been a trap. The JVM reads its limit only at startup, so it would still think it could use 2.7 GB and the kernel would kill it at 1 GB. Login was down for 33 seconds. A few days later, after confirming logins worked, the old container went.

I also set up an uptime check with an email alert. The outage had lasted almost three hours mostly because nobody knew it had started.

## A small detour: pm2-logrotate that never compressed

Cleaning up disk, I found 114 MB of backend logs in daily files, all plain text, even though `pm2-logrotate` was configured with `compress: true`. Reading the module's code explained it:

```js
const parseBool = (str, defaultVal = false) => {
  if (str === 'true') return true;
  if (str === 'false') return false;
  return defaultVal;
};
```

pm2 passes the setting as the string `"true"`, but the `pmx` library the module uses runs everything through an auto-cast first, so by the time it reaches this function it is the boolean `true`. A boolean is not the string `'true'`, so it falls through to the default, `false`. Compression had been silently off since version 3.0.0. It turned out to be a known issue, fixed in 3.0.1, released about a month earlier. Upgrading the module did not restart the backend, and gzipping the old files took them from 114 MB to 9 MB.

## The real fix: stop building on production

Everything above makes the VM survive a bad moment. None of it changes the fact that we were running a 2 GB build on the machine that serves users. So the main piece of work was moving the build somewhere else.

We already had Woodpecker CI running on a small VM, with manual-only deploys and SSH keys that can each run one fixed command. The staging frontend VM had Node, the npm token and enough free RAM, and it only serves staging. So the plan became: build there, and stream the finished files to production.

<svg viewBox="0 0 720 250" role="img" aria-label="Flow: CI runs a build command on the staging frontend VM and pipes its output into a publish command on the production VM" style="width:100%;height:auto;display:block;margin:1.5rem 0"><defs><marker id="ahb1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--text-muted)"/></marker></defs><rect x="260" y="12" width="200" height="56" rx="8" style="fill:var(--surface);stroke:var(--line);stroke-width:1.4"/><text x="360" y="36" text-anchor="middle" style="font-family:inherit;font-size:13px;font-weight:600;fill:var(--text)">CI (Woodpecker)</text><text x="360" y="54" text-anchor="middle" style="font-family:inherit;font-size:11px;fill:var(--text-muted)">manual run, holds two keys</text><rect x="20" y="150" width="250" height="78" rx="8" style="fill:var(--surface);stroke:var(--line);stroke-width:1.4"/><text x="145" y="174" text-anchor="middle" style="font-family:inherit;font-size:13px;font-weight:600;fill:var(--text)">Staging frontend VM</text><text x="145" y="192" text-anchor="middle" style="font-family:inherit;font-size:11px;fill:var(--text-muted)">checks commit + prod settings</text><text x="145" y="208" text-anchor="middle" style="font-family:inherit;font-size:11px;fill:var(--text-muted)">npm ci, vite build, tar.gz</text><rect x="450" y="150" width="250" height="78" rx="8" style="fill:var(--surface);stroke:var(--accent);stroke-width:2.2"/><text x="575" y="174" text-anchor="middle" style="font-family:inherit;font-size:13px;font-weight:600;fill:var(--text)">Production VM</text><text x="575" y="192" text-anchor="middle" style="font-family:inherit;font-size:11px;fill:var(--text-muted)">verify, publish, health check</text><text x="575" y="208" text-anchor="middle" style="font-family:inherit;font-size:11px;fill:var(--text-muted)">auto rollback, prune old chunks</text><line x1="300" y1="68" x2="175" y2="150" style="stroke:var(--text-muted);stroke-width:1.5;stroke-dasharray:5 4;" marker-end="url(#ahb1)"/><line x1="420" y1="68" x2="545" y2="150" style="stroke:var(--text-muted);stroke-width:1.5;stroke-dasharray:5 4;" marker-end="url(#ahb1)"/><text x="205" y="104" text-anchor="middle" style="font-family:inherit;font-size:10px;fill:var(--text-muted)">ssh: "prod-build &lt;sha&gt;" only</text><text x="520" y="104" text-anchor="middle" style="font-family:inherit;font-size:10px;fill:var(--text-muted)">ssh: "frontend-publish &lt;sha&gt;"</text><line x1="270" y1="189" x2="450" y2="189" style="stroke:var(--accent);stroke-width:2;" marker-end="url(#ahb1)"/><text x="360" y="180" text-anchor="middle" style="font-family:inherit;font-size:10.5px;fill:var(--text)">stdout piped to stdin</text><text x="360" y="210" text-anchor="middle" style="font-family:inherit;font-size:10px;fill:var(--text-muted)">header + tar.gz, never stored on CI</text></svg>

The whole deploy step is one line:

```bash
set -o pipefail
ssh build-host "prod-build $SHA" | ssh prod-host "frontend-publish $SHA $RUN"
```

Each side is reached through a forced-command key, so the build key can only build prod commits and cannot touch staging, and the prod key can only run a handful of deploy actions. The staging VM and production share no key at all. The CI box is the only thing that talks to both.

### A stream format with a checksum

The build side writes one header line, then the archive:

```
FE-STREAM 1 <commit> <size in bytes> <sha256>
<exactly size bytes of tar.gz>
```

The publish side reads the header, reads exactly that many bytes into a temp folder, and checks the size and the hash. A dropped connection halfway through becomes "truncated stream: got 4874 of 17906741 bytes" and nothing is touched. It also refuses archives with absolute paths or `..` in them, checks that every file the new `index.html` references actually exists in the archive, and checks free disk before extracting.

### Guards against shipping staging config to production

Vite bakes the `VITE_*` values into the bundle at build time, and the builder now lives on a staging machine. Shipping a bundle that points at the staging API to real users would be an easy and embarrassing mistake. So the build refuses to start unless the env file has every expected key and the API and auth URLs are production hosts. After the build, it refuses to send anything if any file contains the staging hostname or `localhost:`. I checked the current production bundle first: zero hits, so no false alarms.

### Publish, then prove it, then roll back on its own

Publishing works the way the old script did: copy every asset first, then swap `index.html` in atomically, so a visitor never gets an `index.html` pointing at files that are not there yet. The health check got stronger. It fetches `index.html` through nginx, confirms it is the new one, and requests every JS and CSS file it references. If anything fails, the previous build goes back automatically and the step fails with a clear message.

One detail took a second try. The first version saved the snapshot of the previous build straight into the rollback folder. That meant a failed deploy would overwrite the older snapshot with the build it had just rolled back to, and a later manual rollback would do nothing useful. Now the snapshot goes into a `.next` folder and only replaces the saved one after the new build is healthy.

## 1.6 GB of old JavaScript

While planning this I looked at the web root. It was 565 MB, plus a 565 MB rollback copy and a forgotten 459 MB backup. About 1.6 GB in total, when the live build was 24 MB.

The deploy script had never deleted old hashed chunks, on purpose: a browser tab opened before a deploy still asks for the old chunk files when you click into a page it has not loaded yet. Delete them and that tab breaks. But nothing ever cleaned them up either. 1,843 old files, most of them weeks old.

Deleting them naively would cause two problems.

**Open tabs break on navigation.** The app lazy loads about 119 routes and components. A tab on the old version asks for an old chunk, gets a 404, and Vite throws "Failed to fetch dynamically imported module". On staging it was even worse. `vite preview` answers a missing chunk with the SPA fallback, so the browser receives `index.html` with a 200 and fails with a MIME type error instead.

**Cached index.html.** nginx was serving `index.html` with no `Cache-Control` header, only `Last-Modified`. Browsers are allowed to cache that heuristically, roughly 10% of the time since it last changed. After a deploy, some browsers would load an old `index.html` that points at deleted files and show a white screen on first load.

The fixes were small:

1. `Cache-Control: no-cache` on `index.html`, so browsers check with the server on every load (a cheap 304) while hashed assets keep their one-year cache. There is a classic nginx trap here. A `location` block with its own `add_header` drops every `add_header` from the server level, so the security headers had to be repeated inside it. I checked `/`, a deep link and `/index.html` with curl before calling it done.
2. A `vite:preloadError` listener in the frontend that reloads the page once. A timestamp in `sessionStorage` stops a reload loop if the new version is broken too.
3. Pruning after every healthy deploy. A chunk is kept if it belongs to the live build, the previous build or the two before that, or if it is younger than 14 days. Everything else goes.

The first real deploy pruned 1,576 files and took the web root from 573 MB to 95 MB.

## Proving the new builder makes the same bundle

Before switching anything, I built the exact commit that was live on production, on the staging VM, and compared the two. Same file count, 112 each. Different hashes on 32 of them.

That looked bad until I diffed one. The only difference in that chunk was the name of the entry chunk it imports. Chunks reference each other, so one small change anywhere renames everything downstream. Replacing every `-xxxxxxxx.js` with a placeholder and comparing again left exactly one real difference, in one variable:

```
VITE_BUILD_ID:"1796616220730"   vs   VITE_BUILD_ID:"1796742663825"
```

Our Vite config stamps the build time into every build. Everything else was byte for byte the same.

## Tests that earned their keep

I wrote the build and publish scripts test first, as plain bash tests running in a Debian container with shellcheck. That felt slightly over the top for deploy scripts, right up until the tests caught two bugs that would have bitten on the first real run.

The free disk check broke on a large disk. awk printed the number in exponent notation (`4.51127e+11`), and bash's integer comparison choked on it. Comparing in kilobytes fixed it.

Every successful deploy exited with an error. The cleanup trap referenced a variable that was `local` to `main`. The `EXIT` trap runs after `main` has returned, the variable no longer exists, and `set -u` turns that into "unbound variable" and a non-zero exit.

Both are the kind of thing you only find by actually running the code end to end, and I'd much rather find them in a container than in a production pipeline log.

## Rollout, and the secret that wasn't

The rehearsal went well. A dry-run mode publishes into a scratch copy of the web root, so I could run the real stream, pruning and the failure cases on production without touching the live site: a corrupted stream, a truncated one, a mismatched commit, a staging env file, a commit not on the production branch, and a forced health failure. All refused, or rolled back.

Then the first real pipeline run failed in a second, before any step started: `secret "prod_build_key" not found`. It had been added the day before. Except it hadn't, quite.

The server log showed no failed request, so nothing had been rejected. The database had no such secret anywhere. What it did have was the build key sitting inside `prod_deploy_key`. Woodpecker never shows a saved secret's value, so the edit form on an existing secret has an empty value box. Pasting a new key into that box and saving replaces the old one. The prod deploy key had been overwritten.

I confirmed that without printing any key material by comparing fingerprints: read each stored value, write it to a temporary file, run `ssh-keygen -lf`, delete the file. The backend repo still had the correct key, so after a backup I copied that value back into the frontend's secret, and the build key went in as a new secret.

The rollback drill found one more gap. The rollback pipeline runs on Woodpecker's `deployment` event, but the prod key had only ever been allowed for `manual` runs. So the rollback button had never actually worked, on either repo, since the day it was set up. It just had never been pressed. Allowing the deployment event fixed it. The build key stays manual only, since a rollback never builds anything. After that, the drill worked: the previous build came back with the exact `index.html` hash from before any of this started, and the next run deployed forward again.

## Retiring the old way

The last step was making sure nobody, including me, runs the old on-box deploy out of habit. The old script now prints where to go instead and exits without changing anything. A small script on my laptop runs the same build-and-stream pipe as CI for when I want to deploy from a terminal, with `--check`, `--dry-run`, `--status` and `--rollback`.

## What I'd take from this

**"Running" is not "reachable".** The hypervisor's view and the guest's view can disagree. The serial console was the one place that showed the truth, and "network is unreachable" versus "connection timed out" was the clue that mattered.

**Look for the failure before the symptom.** The site died an hour after the actual fault. If I had only read the logs around the outage, I'd have found nothing useful.

**Don't build on the machine that serves users.** It is obvious written down. It was not obvious while the build fit, and it kept fitting right up until it didn't.

**Make the deploy prove itself.** Checksums on the transfer, a check that every referenced asset loads, and an automatic way back. The rollback drill found a button that had never worked. That is exactly why you press it on a calm day.

**Secrets UIs are sharp.** An empty value box in an edit form means "hidden", not "empty". Fingerprints let you check what is stored without ever looking at it.

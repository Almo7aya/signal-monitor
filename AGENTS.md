# AGENTS.md: working on signal-monitor

This is the handover for an agent picking up signal-monitor. Read it before changing anything.
- **What it does:** `README.md` covers the features, supported hardware, install, use, settings, HTTP API and layout. This file doesn't repeat it.
- **What's here:** how the work is done, the owner's rules, where the code lives, what's installed, and what's open.
- **Machine details:** the gateway's address and login, the routers' addresses, the installed config and the data on the gateway are in **`AGENTS.local.md`**. It is git-ignored and never committed. If it's missing, ask the owner.

## The project in one paragraph

signal-monitor is a live LTE signal monitor for two 4G routers. It is served by the OpenWrt gateway in front of them; the owner's is a Raspberry Pi 4 on OpenWrt 24.10.
- **The server:** one Python 3 process (`signalmon.py`, standard library only). It reaches each router's modem over telnet:
  - **the "old" router** (ZTE ZX297520V3, a Tozed ZLT S25): firmware `nv` values, plus one AT command per poll;
  - **the "new" router** (a Tozed CPE with a SIMCom SIM7906E): `AT+CLTEINFO?` every second through its `atcmd`, and the neighbour cells every 30 s.
- **The page:** a single `index.html` with vanilla JS, canvas charts and WebAudio tones.
- **Also on the page:** per-WAN bandwidth from the gateway's own counters, mwan3 state, and speed tests through `mwan3 use`.
- **Packaging:** a procd service, a ubus API (rpcd plugin) and a LuCI page with an on/off switch. It is off by default and turns itself off after a while.

There is one owner. The repo is **public** on GitHub (`Almo7aya/signal-monitor`, `origin`, branch `main`), MIT licensed. It's deployed from the working tree; there are no releases and no CI.

## Hard rules (the owner's)

1. **Ask before turning the monitor on, or running anything that talks to the routers' modems.** That includes a manual `signalmon.py` run and `tn.py`.
   - **The ZTE router reboots when polled too hard.** 4 AT commands a second rebooted it, and so did 1 poll a second with an AT command.
   - **The SIMCom's AT channel is shared with its dialer.** `atcmd` replies can arrive one command late. Raw `atcmd` tests once desynchronised it so badly that it couldn't redial until it was rebooted.
   - Never lower the limits in `configure()`: old router 2 s with AT (1 s without), new router 0.5 s, neighbours 5 s. Never add AT commands to a poll without the owner.
2. **Never reboot a router or run WAN checks without the owner's OK, and never bundle them into another step.**
   - A speed test is a WAN check (`mwan3 use wanX curl …`). So are `mwan3 interfaces` and pings on WAN devices.
   - The owner decides the timing, even when a test leaves a router needing a reboot.
3. **The WANs are LTE with a small data budget.** All background monitoring together may use about 40 MB a day.
   - The monitor itself uses WAN data only for speed tests: about 3–10 MB each at 10 s, more on a fast line. They only run on a button press; never schedule or automate them.
   - Polling the routers and reading the gateway's counters stay on the LAN. Estimate the daily cost of anything new that touches a WAN.
4. **Not while someone is playing.** The old router's lines carry the owner's game traffic.
   - Its CPU is weak, and polling it (AT especially) can disturb the line.
   - Keep the monitor off (or the old router's AT off) during matches. Ask if unsure.
5. **Secrets and the public repo:**
   - The SIMCom's telnet password lives only in `/etc/config/signalmon` on the gateway. Never print, log or commit it. Mask it when reading the config: `uci show signalmon | sed 's/\(password=\).*/\1<masked>/'`. The shipped default is `CHANGE_ME`.
   - Code, the README and commits use generic example addresses only. No real addresses, host names or the owner's labels.
   - Before every push, scan the diff and the commit messages.
6. **Deploying changes the owner's live gateway.**
   - `install.sh` reloads rpcd and restarts it if the `signalmon` ubus object doesn't show up. It also clears LuCI's caches and restarts the monitor if it's on.
   - Ask before deploying, and don't deploy during a match.
7. **Leave everything else on the gateway alone.** That's mwan3, the network config, the game routing and the other monitoring tools. This project only reads them (`ubus call network.interface.<wan> status`, `ubus call mwan3 status`, `/sys/class/net`).
8. **Commits:**
   - Stage explicit paths, never `git add -A`.
   - Subject style, from `git log`: `Area: what changed, in plain words`.
   - Push only when the owner asks.
9. **Copy:** plain English, British spelling (neighbour, colour), no marketing tone. Say what happens. Match the README's voice.

## Day-to-day workflow

There is nothing to build. Edit the files under `files/`, then from the repo root in PowerShell:

```powershell
.\deploy.ps1 -Router <login@gateway>     # or set $env:SIGNALMON_ROUTER once (see AGENTS.local.md)
```

- **What `deploy.ps1` does:**
  1. Tars `files/`, `install.sh` and `uninstall.sh`.
  2. Copies the tar with `scp -O` (the legacy protocol, for Dropbear) and unpacks it in `/tmp/signalmon-src`.
  3. Strips CRs and runs `install.sh`.

  `deploy.sh` does the same from Linux or macOS.
- **What `install.sh` does:**
  - It copies `files/` to `/`, **but keeps an existing `/etc/config/signalmon`**. New options in the shipped config never reach an installed gateway; there, the defaults in `signalmon.py` apply. A new option needs a code default, or a `uci set` by hand with the owner's OK.
  - It adds every installed path and the data directory to `/etc/sysupgrade.conf`, so they survive firmware upgrades.
  - It enables the init script at boot. The service starts at boot only if it was left on.
- **Page edits** (`index.html`) need no restart: the server re-reads the file on every request. **Python changes** need a restart, which `install.sh` does only if the monitor is on.
- **Checks:** there are no tests.
  - Check Python syntax on the gateway without starting anything: `python3 -m py_compile` on a copy in `/tmp`.
  - Then check `ubus call signalmon status`. It's read-only and doesn't poll the routers.
- **On and off:**
  - `ubus call signalmon start | stop | status | extend '{"minutes":60}'`, or the switch in LuCI → Services → Signal Monitor (ask before `start`; hard rule 1).
  - The page is on port 8765 of the gateway's LAN address while it runs.
  - procd sends the server's output to the system log (`logread`).
- **A manual run for testing** (it polls the routers, so ask first): `python3 /usr/share/signalmon/signalmon.py --port 8766 --no-old-at`.
- **Remove it** with `sh uninstall.sh`, which keeps the settings and data. `--purge` also deletes the settings.

## Where things live

| File (under `files/`) | What |
|---|---|
| `usr/share/signalmon/signalmon.py` | Everything server-side. `configure()` reads UCI, applies command-line overrides and enforces the poll floors. `OldRouter` reads `nv`, then alternates `AT+CESQ` and `AT+ZRSSI` through `at_cmd`. `NewRouter` logs in, runs `atcmd 'AT+CLTEINFO?'` and, every `neighbour_every`, `AT$QCRSRP?`. `Bandwidth` keeps 1 s per-WAN counters plus mwan3 status every 10 s. `speedtest()` is a generated shell script (`SPEED_SCRIPT`): idle pings, background traffic, parallel `mwan3 use … curl`, and `ping -i 0.5` as the sampling clock. It also holds the snapshot and spot logic, the auto-off watcher and the HTTP handler. |
| `usr/share/signalmon/tn.py` | A minimal telnet client (option negotiation, read until a regex or silence). It also works as a command-line tool. Its docstring says `--pass`; the flag is `--password`. |
| `usr/share/signalmon/index.html` | The whole page. It polls `/data` every second and `/speeds` when needed. It has charts, per-antenna bars, spot measurements, the speed-test card, snapshots (composed in a canvas, sent as PNG) and tones. Page preferences (reference snapshot, tone settings) are kept in `localStorage`. |
| `etc/init.d/signalmon` | The procd service, `START=99`. It runs only while `main.enabled=1`, writes `/var/run/signalmon/started` and `off_at`, and restarts on config changes. |
| `usr/libexec/rpcd/signalmon` | The ubus object `signalmon`: `status`, `start`, `stop`, `extend`. |
| `www/luci-static/resources/view/signalmon/index.js` | The LuCI page: the on/off card, "Restart the timer", the embedded monitor (an iframe that loads only when opened) and the settings form. |
| `usr/share/rpcd/acl.d/…`, `usr/share/luci/menu.d/…` | The ACL and the menu entry (Services → Signal Monitor). |
| `etc/config/signalmon` | The shipped default settings (kept on update; see above). |

- **Router details worth knowing:**
  - **The ZTE stores per-port RSRP as value + 140.** `AT+ZRSSI` gives `-52,3`, which means −52.3 dBm. `AT+CESQ` values are converted to dBm/dB in `OldRouter.poll`. The firmware refreshes `nv` only about every 3 s; the page shows SINR's age.
  - **The SIMCom's `AT+CLTEINFO?`** gives 4 antenna chains (RSRP, RSRQ, RSSI, SINR), MIMO, rank, MCS, CQI, the RRC state and carrier-aggregation lines.
  - `earfcn_band()` knows only bands 1, 3, 7, 8, 20, 28, 38, 40 and 41.
- **On the gateway:**
  - The data directory (default `/root/signalmon`) holds `snapshots/`, `speedtests.jsonl`, `signal_spots_*.csv` and `signal_speed_*.csv`. It's persistent.
  - Per-poll CSV logs go to `/tmp/signalmon` (RAM, to spare the SD card).
  - Run state is in `/var/run/signalmon/`.
- **HTTP API:** as in the README, plus `GET /snapshots/<name>.png`, which serves a saved snapshot picture.

## Product decisions to respect

- **It polls only while it's on.** Off by default, auto-off after 60 minutes by default, and at boot only if it was left on. The routers' modems are fragile; this isn't a background service.
- **No dependencies beyond `python3` and what OpenWrt with LuCI and mwan3 already has.** Standard library only. No external page assets.
- **No login,** and it listens on the LAN address only. Don't add features that assume it's exposed.
- **One speed test at a time,** so tests never skew each other. Each test measures other traffic on the tested WANs for about 1 s first, and the page warns if the line was already busy.
- **Compare changes on each router, not absolute numbers across routers.** The two modems report SINR differently. The SIMCom's per-chain SINR is much lower than its throughput suggests, because it combines 4 antennas.
- **Bandwidth comes from the gateway's own interface counters.** It costs no WAN data and includes all traffic on each WAN, so it doubles as "who is using which line right now".

## Current state (2026-12-14)

- `main` equals `origin/main` at `0d3615d` (2026-10-24), the only commit. The working tree is clean.
- **Installed on the owner's gateway:** all 8 code files match the repo byte for byte (MD5, checked 2026-12-14).
  - The config is the owner's own, last changed 2026-11-20. Its `wans` and `ping_wan` aren't set, so the code defaults apply (new router `wan1`; old router `wan2 wan3 wan4`, pinging `wan3`). According to the owner's notes, that matches how the lines map to the two routers.
- **Off on 2026-12-14:** `enabled=0`, not running, enabled at boot (it will stay off).
- **Last used 2026-11-20.** That day's speed test on the new router returned 0.0 Mbit/s and 0 MB, and the config was edited 20 minutes later. Before that: five speed tests and three snapshots on 2026-10-23.

### Open items

1. **Do new-router speed tests work again?** The 2026-11-20 test returned nothing, and nobody has checked since. Running one is a WAN check: ask first.
2. **A gentler source for the SIMCom (suggested in the owner's network notes, 2026-10-23, not done):**
   - Read the file the firmware writes itself, `/tmp/.devinfo_module_data` (RSRP, RSRQ, SINR, RSSI, PCI, band, MCS), instead of sending `atcmd` every second on the AT channel the dialer shares.
   - It would probably lose the per-antenna detail. That trade-off is the owner's call.
3. **Small things:**
   - `tn.py`'s docstring says `--pass`.
   - The README's API table lacks `GET /snapshots/<name>.png`.
   - `earfcn_band()` covers only the bands listed above.
4. **The last speed test (2026-11-20) returned 0 Mbit/s.** The owner chose on 2026-12-14 to leave it for now: running one uses LTE data and counts as a WAN check.

## When unsure

Ask the owner. They prefer a short question to a wrong guess on anything that touches the routers, the WANs or the live gateway. For everything else, act, then say plainly what was done and what wasn't.

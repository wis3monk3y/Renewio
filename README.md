<div align="center">

<img src="docs/screenshots/banner.png" alt="Renewio — Sideloaded apps die in 7 days. Keep them alive." width="860" />

<br/>

<img src="docs/screenshots/icon.png" width="94" alt="Renewio" />

# Renewio

A free macOS menu-bar app that renews sideloaded IPAs.<br/>
Fetch from GitHub, resign with your free Xcode Personal Team, install to Apple TV, iPhone, or iPad.

<br/>

<p>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-1A1A24?style=flat&labelColor=0A0A0F" />
  <img alt="Apple TV · iPhone · iPad" src="https://img.shields.io/badge/Apple%20TV%20%7C%20iPhone%20%7C%20iPad-F59E0B?style=flat&labelColor=0A0A0F" />
  <a href="https://github.com/wis3monk3y/Renewio/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/wis3monk3y/Renewio?style=flat&color=F59E0B&labelColor=0A0A0F&label=release" /></a>
  <a href="https://github.com/wis3monk3y/Renewio/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/wis3monk3y/Renewio?style=flat&color=F59E0B&labelColor=0A0A0F&logo=github" /></a>
  <a href="https://github.com/wis3monk3y/Renewio/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/wis3monk3y/Renewio/total?style=flat&color=F59E0B&labelColor=0A0A0F&logo=github&label=downloads" /></a>
</p>

<p>
  <a href="https://github.com/wis3monk3y/Renewio/releases/latest"><strong>Download for Mac — latest .dmg</strong></a>
</p>

<br/>

<img src="docs/screenshots/store/01-hero.png" width="196" alt="Sideloaded apps die in 7 days" />
<img src="docs/screenshots/store/02-countdown.png" width="196" alt="Every app wears a live clock" />
<img src="docs/screenshots/store/03-renew.png" width="196" alt="One click. Signed again." />

<img src="docs/screenshots/store/04-setup.png" width="196" alt="Pair once. Renew forever." />
<img src="docs/screenshots/store/05-security.png" width="196" alt="Scanned before you sign" />
<img src="docs/screenshots/store/06-privacy.png" width="196" alt="Your Mac does the signing" />

<details>
<summary><sub><b>Plain screenshots</b>, straight from the menu bar</sub></summary>
<br/>

<img src="docs/screenshots/popover.png" width="280" alt="Menu-bar popover" />
<img src="docs/screenshots/app-card.png" width="280" alt="App card countdown" />
<img src="docs/screenshots/settings.png" width="280" alt="Settings with paired device" />

<sub><b>Popover</b> &nbsp;·&nbsp; <b>App card</b> &nbsp;·&nbsp; <b>Settings</b></sub>

</details>

</div>

## What it does

<table>
<tr>
<td width="50%" valign="top">

### Renew

- Fetch an unsigned `.ipa` from a **GitHub release**, or drop a local file
- Resign on your Mac with your free **Xcode Personal Team**
- Install to a paired **Apple TV, iPhone, or iPad** via `devicectl`
- **Renew all** — every app on a device in one action
- **Auto-renew** and per-app **auto-update** when a newer release lands

</td>
<td width="50%" valign="top">

### Countdown

- A **live 7-day clock** per app, per device
- **Active** vs **Renew soon**, with a draining progress bar
- Local **expiry notifications** before the profile dies
- **Update badges** when a newer GitHub release is available
- One tap on the card to resign and reinstall

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Setup

- Pair a device once in Xcode, then pick it in Settings
- Team ID **auto-detected** when possible
- Paste a GitHub HTTPS clone URL or drop an `.ipa`
- Add once — no calendar reminders, no hand re-signing
- Menu-bar popover stays out of the way until you need it

</td>
<td width="50%" valign="top">

### Your Mac

- Signing credentials **never leave your Mac**
- Shared **pre-install security** scan before you resign
- Nothing installs on a **blocked** report
- Config and logs stay local under Application Support
- Personal / private use unless otherwise noted

</td>
</tr>
</table>

## How it works

1. **Download** — Renewio fetches an unsigned `.ipa` from a GitHub release, or from a file you drop in.
2. **Sign** — Your IPAs are resigned on your Mac with your free Xcode Personal Team (`xcodebuild`, `codesign`).
3. **Install** — The signed app is sent to your paired device (`devicectl`), after the security check when enabled.

Every app wears a live countdown. When one runs low, renew in one click — or renew everything at once.

## Download

Get the latest `.dmg` from [Releases](https://github.com/wis3monk3y/Renewio/releases/latest), open it, and drag **Renewio** into Applications.

Or build from source:

```bash
./scripts/install-renewio.sh
open -a Renewio
```

| Platform | Status |
|---|---|
| macOS 14+ | Supported |
| Apple TV | Supported |
| iPhone / iPad | Supported |

## Requirements

- macOS 14 or later
- Xcode with tvOS and/or iOS platforms installed
- Apple ID signed into Xcode (Settings → Accounts)
- Device paired (Xcode → Window → Devices and Simulators)

<details>
<summary><strong>Set up in 2 minutes</strong></summary>

1. Click the menu-bar icon, then the gear (Settings).
2. Confirm your Team ID (auto-detected when possible).
3. Add a paired device.
4. Click **+ Add app** and paste a GitHub HTTPS clone URL (e.g. `https://github.com/bobsupra/NuvioTVOS.git`) or drop a local `.ipa`.
5. Save. From then on, renew from the app card — or let Auto-renew handle it.

</details>

<details>
<summary><strong>What makes it different</strong></summary>

- **Live 7-day countdown** per app, per device, with local expiry notifications.
- **Renew all** — refresh every app on a device in one action.
- **Update badges** — when a newer release is available, the card shows the new version.
- **Security check before you sign** — each release is shared-scanned and vetted; nothing installs on a blocked report.

</details>

<details>
<summary><strong>Under the hood</strong></summary>

- `Renewio/` — SwiftUI `MenuBarExtra` app (360pt popover, 1:1 UI in the plain screenshots above).
- `scripts/renewio.sh` — download → provision → resign → `devicectl install`.
- `scripts/build-renewio.sh` — Release build into `dist/`.
- `scripts/install-renewio.sh` — build, install to `/Applications`, create DMG.
- Config: `~/Library/Application Support/Renewio/config.json`. Logs: `~/Library/Logs/Renewio/`.

Shared security reports (Supabase + GitHub Actions scanners) are summarized in [progress.md](progress.md). Signing credentials never leave your Mac.

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

- **“Setup needed”** — add a Team ID, a paired device, and at least one app from Settings.
- **Renew fails** — open the error log in the app card and copy it; check that Xcode is signed in and the device is paired and unlocked.
- **Stale builds** — rebuild with `./scripts/build-renewio.sh` and relaunch.

</details>

<details>
<summary><strong>License</strong></summary>

Personal / private use unless otherwise noted.

</details>

## Privacy

Renewio resigns on your Mac with the Apple tools already installed. There is no cloud signing service and no account to create for the app itself. Shared security reports (when enabled) are keyed by unsigned IPA hash — your Team ID and signing credentials stay local.

<div align="center">

Built for people who sideload to Apple TV and don't want to re-sign every week.

[Download](https://github.com/wis3monk3y/Renewio/releases/latest) · [Releases](https://github.com/wis3monk3y/Renewio/releases) · [Issues](https://github.com/wis3monk3y/Renewio/issues)

</div>

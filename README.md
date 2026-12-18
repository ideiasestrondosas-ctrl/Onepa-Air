<a id="top"></a>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/onepa-air-lockup-dark.svg">
    <img src="branding/onepa-air-lockup-light.svg" width="420" alt="Onepa Air">
  </picture>
</p>

### Professional playout, controlled from your browser.

Onepa Air is broadcast playout software for Windows and Linux: playlist control, media library,
as-run logs and an operator console, with one SRT or RTMP output. The runtime runs locally; the UI is
in a browser on the same machine. The public edition is a single-channel (1080p) experimental build
with the full runtime included (FFmpeg, ffprobe, MediaMTX, UI).

[ Download latest ](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases/latest) · [ Screenshots ](#screenshots-live-ui) · [ What's in / out ](#public-edition--what-is-included-and-what-happens) · [ EULA ](./EULA.md) · [ Changelog ](./CHANGELOG.md) · [ Issues ](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)

<p align="center">
  <img alt="status: experimental" src="https://img.shields.io/badge/status-experimental-orange">
  <img alt="platform: Windows | Linux" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue">
  <img alt="edition: 1 channel, 1080p" src="https://img.shields.io/badge/edition-1%20channel%20%C2%B7%201080p-blue">
  <img alt="license: proprietary EULA" src="https://img.shields.io/badge/license-proprietary%20EULA-lightgrey">
</p>

> [!WARNING]
> **Experimental builds** — evaluation only; not approved for unattended or production on-air use.
> **Subject to change** — names, tags, assets and docs may change without notice. See [EULA](./EULA.md).
> Public edition: **1 ON AIR channel**, max **1080p**, **30 days per start**, mandatory **OnepaAir / EXPERIMENTAL** overlay,
> **UI and API only on 127.0.0.1**, **one SRT or RTMP destination**.

<p align="center"><a href="screenshots/tour.gif"><img src="screenshots/02_playout.png" width="860" alt="Onepa Air alpha.110 showing a synthetic clip playing in the rundown and the channel on air"></a></p>

[Watch the 12-second tour](screenshots/tour.gif) from sign-in and the media library to the active rundown and as-run log.

## Contents

- [What’s new](#whats-new) · [Quick start](#quick-start) · [Why Onepa Air](#why-onepa-air) · [Requirements](#requirements) · [Public edition](#public-edition--what-is-included-and-what-happens) · [Screenshots](#screenshots-live-ui) · [Versioning](#versioning) · [License](#license) · [Support and feedback](#support-and-feedback) · [Credits](#credits)

<a id="whats-new"></a>
## What’s new in 1.76.0-alpha.110

The public release taken from this source build is `public-v0.2.8_alpha.110`.

The public repository now includes a dark-mode logo, a clearer overview of the public edition, new playout and tour captures, and issue forms for bug reports and feature requests.

- Skip on a stopped channel is refused and no longer puts the channel on air; the Skip button is disabled while the channel is stopped.
- All remaining browser pop-ups (confirm, prompt, alert) are now in-app dialogs that work with the keyboard. If the channel or session changes while a dialog is open, it closes without sending anything.
- Alerts hide credentials in URLs, sensitive query values and SRT passphrases, on screen and in exports.
- Air command texts are translated into all supported languages.

Public edition limits are unchanged: **1 channel**, max **1080p**, UI/API only on **127.0.0.1**, the **OnepaAir / EXPERIMENTAL** mark burned into the air output, **30 days** per start, administrator created on first start (no default password), one SRT or one RTMP destination.

Earlier public notes remain in [CHANGELOG.md](./CHANGELOG.md).

<a id="quick-start"></a>
## Quick start (Windows | Linux)

No install scripts are required for the day-to-day path: download the runtime from [Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases/latest) in the browser, extract, start, and open the web UI.

| Step | Windows | Linux |
|------|---------|-------|
| 1. Get package | Releases → `onepa-air-windows-amd64.zip` | Releases → `onepa-air-linux-amd64.zip` |
| 2. Start | Double-click `scripts\run.bat` | `bash scripts/run.sh` |
| 3. Open | http://127.0.0.1:8080/ | same |
| 4. Stop later | `scripts\stop.bat` | `bash scripts/stop.sh` |

Read and accept the [EULA](./EULA.md) before first use (1 channel, 1080p, 30 days per start, mandatory overlay, UI/API on 127.0.0.1). Extract the zip (for example `C:\OnepaAir` or `~/onepa-air`) and start on the machine that runs playout; open the browser on the same machine, or use an SSH tunnel to port 8080. There is no default password — the administrator is created on first start. No in-app update and no Host Admin in this edition.

Use the zip: each one includes `onepa-control`, the Operator UI, MediaMTX, FFmpeg/ffprobe, config and start scripts. The control binary on its own does **not** include the package FFmpeg. Check integrity with `SHA256SUMS.txt`.

## Why Onepa Air

- Operate playlists, manage the media library, and review as-run logs in the browser.
- Run the local Windows or Linux package with FFmpeg, ffprobe, and MediaMTX included.
- Send one SRT or RTMP output and follow playback in the operator monitor.
- Evaluate a single channel with both the operator UI and API bound to loopback.

## Requirements

Windows 10/11 x64 needs no extra packages; the runtime is bundled. Minimum to install and run the Linux package:

| Item | Minimum | Recommended |
|------|---------|-------------|
| Architecture | x86_64 (amd64) | — |
| Distribution | glibc 2.28 or newer (Ubuntu 20.04+, Debian 10+, RHEL/Rocky/Alma 8+) | Ubuntu 22.04 or 24.04 LTS (tested) |
| CPU | 4 vCPU | 8 vCPU |
| RAM | 8 GB | 16 GB |
| Free disk | 40 GB (package ~400 MB + media) | 80 GB |
| GPU | Not required (software H.264 encode) | — |

Also needed on Linux:

- `bash` and an unzip tool (`sudo apt install unzip` on Ubuntu/Debian if missing);
- a browser on the same machine (the UI is loopback only; on a server without desktop use an SSH tunnel to port 8080);
- free local ports 8080, 1935, 8888, 8890 and 9997 (all bound to 127.0.0.1);
- outbound network to your one SRT or RTMP destination.

Extract with `unzip` (keeps the executable bits), then `bash scripts/run.sh`. No root and no system packages beyond the above are needed: FFmpeg, ffprobe and MediaMTX are included.

## Public edition — what is included and what happens

| On | Off until a later public release |
|----|----------------------------------|
| Local login, first-run administrator, 1 channel, library, playlists (clip and gap), Start/Stop/Take/Next/Emergency, one SRT or RTMP output, monitor, as-run, status, alerts, logs, basic settings, 17 languages | CG, client logo, EPG, schedule, live inputs, continuous output, multiple destinations, SCTE, BXF/MOS, QC, external metadata, reports, extra users, 2FA, HA, commercial licence, Host Admin, updates, backup, hardware profiles, captions |

- The **OnepaAir / EXPERIMENTAL** mark is burned into every public air output. It cannot be turned off in this edition.
- Each process start runs for **30 days**. The UI and the log warn at 24 hours and at 1 hour. At 30 days the channel stops, the server exits, and the launcher does not restart it. Start the application again to begin a new 30-day run.
- The UI and API listen only on **127.0.0.1**. SRT/RTMP output to one external destination is allowed.
- Features that are off stay closed. Later public versions may open them one at a time; the changelog records each opening.

## Screenshots (live UI)

These captures were taken from the public package. The public edition is one channel. The air output carries the mandatory overlay. Closed modules are not available here.

The captures use a synthetic administrator created on first start. They do not show lab account names, local paths, or stream addresses.

### Operator screens in this public edition

| Screen | Preview |
|--------|---------|
| Login | ![Login](screenshots/01_login.png) |
| Playout / controls | ![Playout](screenshots/02_playout.png) |
| Media library | ![Library](screenshots/04_library.png) |
| As-Run | ![As-Run](screenshots/08_asrun.png) |
| Settings | ![Settings](screenshots/10_settings.png) |

Login on first start creates the administrator. The later screens use the same operator console for the modules that stay open: playlist control, library, as-run and basic settings.

Screens that belong to modules closed in this public edition are not shown here. Host Admin is also closed in this edition, so those facility screens are not published.

## Versioning

Public release tags look like `public-v0.2.8_alpha.110`:

- `public-v0.2.8` — version of the public edition;
- `_alpha.110` — the development alpha the build was taken from.

Each release note names the exact source build (for example *OnepaAir v1.76.0-alpha.110*).

## License

| Item | Value |
|------|-------|
| Type | Onepa Air **proprietary EULA** |
| Status | **Pre-applied / assigned** in the public edition |
| Limit | **1 ON AIR channel**, max **1080p**, mandatory overlay, **30 days per start**, UI/API on **127.0.0.1** only |
| Full text | **[EULA.md](./EULA.md)** |
| Short notice | **[LICENSE](./LICENSE)** |

By downloading or using the binaries in this repository you accept the [EULA](./EULA.md). Source code is **not** distributed. No License Manager is needed for the 1-channel public edition.

[Back to top](#top)

## Support and feedback

Report bugs or ask for help in **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**. For product information, visit **[onepaair.com](https://onepaair.com)**.

Do not share tokens, passwords or diagnostic files containing real credentials in Issues.

## Credits

<details>
<summary>View project credits</summary>

Onepa Air is developed with implementation and independent review passes, then accepted or rejected by the product owner.

| Tool / Agent | Role |
|--------------|------|
| Grok (xAI) | Implementation, Windows packaging, install guidance, log analysis |
| Claude (Anthropic) | Architecture review, concurrency and security review |
| Codex (OpenAI) | Independent design and review passes, test-gap checks |
| GitHub Copilot | Code assistance and review passes |
| Gemini (Google) | UI and repository review |
| OpenCode | Local review and validation passes |
| T3 Code | Review coordination across those passes |

</details>

Public packages are built for Windows and Linux.

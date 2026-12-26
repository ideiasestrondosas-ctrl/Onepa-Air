<a id="top"></a>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/onepa-air-lockup-dark.svg">
    <img src="branding/onepa-air-lockup-light.svg" width="420" alt="Onepa Air">
  </picture>
</p>

<h1 align="center">Onepa Air</h1>

**Professional playout, controlled from your browser.**

Build a playlist, run a channel and see what played — from a browser on your own machine. Onepa Air runs playout locally on Windows or Linux; the full runtime (FFmpeg, ffprobe, MediaMTX, API and Operator UI) is included in the zip. The UI and API listen only on `127.0.0.1`, so open the browser on that machine or use an SSH tunnel.

**[Download latest](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases/latest)** · [Quick start](#quick-start) · [Screenshots](#screenshots-live-ui) · [EULA](./EULA.md) · [Changelog](./CHANGELOG.md) · [Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)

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

<p align="center"><a href="screenshots/tour.gif"><img src="screenshots/02_playout.png" width="860" alt="Onepa Air showing a demo clip playing in the rundown and the channel on air"></a></p>

A demo clip is playing. The rundown shows what's on air and what's next. [Watch the 12-second tour](screenshots/tour.gif)

## Contents

- [What Onepa Air does](#what-onepa-air-does) · [Quick start](#quick-start) · [Screenshots](#screenshots-live-ui) · [How Onepa Air works](#how-onepa-air-works) · [Public edition](#public-edition--what-is-included-and-what-happens) · [Requirements](#requirements) · [What’s new](#whats-new) · [Versioning](#versioning) · [License](#license) · [Questions](#questions) · [Support and feedback](#support-and-feedback) · [Credits](#credits)

<a id="why-onepa-air"></a>
## What Onepa Air does

Onepa Air is broadcast playout software that runs on your own computer. You add clips and build playlists in the library, start the channel, follow it in the browser, and review the as-run log.

- Build clip and gap playlists and run one channel on air.
- Import and organise clips in the media library.
- Follow playout in the browser monitor and review the as-run log.
- Send one SRT or RTMP output to the destination you configure.
- Evaluate the Windows or Linux runtime with FFmpeg, ffprobe and MediaMTX included.

This public edition is an **experimental, single-channel** evaluation build; the exact limits and included features are in [Public edition](#public-edition--what-is-included-and-what-happens) and the [EULA](./EULA.md).

<a id="quick-start"></a>
## Quick start (Windows | Linux)

No install scripts are required for the day-to-day path: download the runtime from [Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases/latest) in the browser, extract, start, and open the web UI.

| Step | Windows | Linux |
|------|---------|-------|
| 1. Get package | Releases → `onepa-air-windows-amd64.zip` | Releases → `onepa-air-linux-amd64.zip` |
| 2. Start | Double-click `scripts\run.bat` | `bash scripts/run.sh` |
| 3. Open | http://127.0.0.1:8080/ | same |
| 4. Stop later | `scripts\stop.bat` | `bash scripts/stop.sh` |

Read and accept the [EULA](./EULA.md) before first use. Check integrity with `SHA256SUMS.txt`. Extract the zip to a folder on the machine that runs playout (for example `C:\OnepaAir` or `~/onepa-air`); on Linux, extract with `unzip` to preserve executable permissions. Start it and open the local UI from step 3 on that machine (or via an SSH tunnel to port 8080). There is no default password — the administrator is created on first start. No Host Admin, in-app update or built-in backup in this edition.

## Screenshots (live UI)

| Screen | Preview |
|--------|---------|
| **Login** — sign in; on first start you create the administrator (there is no default password). | ![Sign-in screen; on first start you create the administrator.](screenshots/01_login.png) |
| **Media library** — upload clips or folders to your media library. | ![Upload clips or folders to your media library.](screenshots/04_library.png) |
| **As-Run** — review playback history by date, title or status. | ![Review playback history by date, title or status.](screenshots/08_asrun.png) |
| **Settings** — main settings: project frame rate, aspect ratio and canvas size. | ![Main settings: project frame rate, aspect ratio and canvas size.](screenshots/10_settings.png) |

Captures from the public package with a synthetic administrator. Screens for modules closed in this edition (and Host Admin) are not shown.

## How Onepa Air works

1. **Add media and build a playlist** — import clips into the library and arrange them in clip or gap playlists.
2. **Start the channel** — the local runtime plays the rundown and sends the output to your destination.
3. **Follow it in the browser** — check the playlist state, as-run, status and alerts (use an SSH tunnel on a remote machine).
4. **Operate the live channel** — use Take, Next, Emergency and Stop while the single channel is on air.

## Public edition — what is included and what happens

| On | Off until a later public release |
|----|----------------------------------|
| Local login, first-run administrator, 1 channel, library, playlists (clip and gap), Start/Stop/Take/Next/Emergency, one SRT or RTMP output, monitor, as-run, status, alerts, logs, basic settings, 17 languages | CG, client logo, EPG, schedule, live inputs, continuous output, multiple destinations, SCTE, BXF/MOS, QC, external metadata, reports, extra users, 2FA, HA, commercial licence, Host Admin, updates, backup, hardware profiles, captions |

- The **OnepaAir / EXPERIMENTAL** mark is burned into every public air output. It cannot be turned off in this edition.
- Each process start runs for **30 days**. The UI and the log warn at 24 hours and at 1 hour. At 30 days the channel stops, the server exits, and the launcher does not restart it. Start the application again to begin a new 30-day run.
- The UI and API listen only on **127.0.0.1**. SRT/RTMP output to one external destination is allowed.
- Features that are off stay closed. Later public versions may open them one at a time; the changelog records each opening.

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

One channel at 1080p25 was also observed running on a 2 vCPU cloud server (CPU median 63%, 95th percentile 86%). That leaves no reliable headroom for concurrent encoding, such as the preview or importing media while on air, so 4 vCPU stays the minimum.

Also needed on Linux:

- `bash` and an unzip tool (`sudo apt install unzip` on Ubuntu/Debian if missing);
- a browser on the same machine (the UI is loopback only; on a server without desktop use an SSH tunnel to port 8080);
- free local ports 8080, 1935, 8554, 8888, 8890 and 9997 (all bound to 127.0.0.1);
- outbound network to your one SRT or RTMP destination.

<a id="whats-new"></a>
## What’s new in 1.76.0-alpha.116

The public release is `public-v0.2.15_alpha.116`. It also brings the changes of alpha.115, which had no public release.

- **Emergency** really goes on air and stays until you leave it with Take or Start.
- **Library:** a video deleted from the watched folder is no longer shown as available, and comes back when the file does. Deleting only removes files inside the library folders. Cover files are no longer accepted in new playlists.
- **Media server:** MediaMTX is started again by itself if it stops working.
- **Windows package:** folders with spaces work, `stop.bat` reports its result correctly, and a second `run.bat` is refused.
- **Security:** an account marked to change its password can do nothing else until it does.
- **Linux:** stopping a child process can no longer end the control itself.
- **Low-bitrate warnings** clear by themselves when the output is good again, and watching the media folder uses much less CPU.

Earlier public notes remain in [CHANGELOG.md](./CHANGELOG.md).

## Versioning

Public release tags look like `public-v0.2.15_alpha.116`:

- `public-v0.2.15` — version of the public edition;
- `_alpha.116` — the development alpha the build was taken from.

Each release note names the exact source build (for example *OnepaAir v1.76.0-alpha.116*).

## License

| Item | Value |
|------|-------|
| Type | Onepa Air **proprietary EULA** |
| Status | **Pre-applied / assigned** in the public edition |
| Limit | **1 ON AIR channel**, max **1080p**, mandatory overlay, **30 days per start**, UI/API on **127.0.0.1** only |
| Full text | **[EULA.md](./EULA.md)** |
| Short notice | **[LICENSE](./LICENSE)** |

By downloading or using the binaries in this repository you accept the [EULA](./EULA.md). Source code is **not** distributed. No License Manager is needed for the 1-channel public edition. Do not alter the packaged MediaMTX configuration or replace the packaged FFmpeg (EULA 1.6).

## Questions

<details>
<summary>Do I need to install FFmpeg, ffprobe or MediaMTX?</summary>

No. The zip includes the runtime, UI, FFmpeg, ffprobe and MediaMTX. On Linux x86_64 you need `bash`, `unzip`, glibc 2.28 or newer, and a browser or an SSH tunnel to port 8080. Do not replace the packaged FFmpeg or change the packaged MediaMTX configuration (EULA 1.6).

</details>

<details>
<summary>Is there a default login?</summary>

No. On first start the login screen asks you to create the administrator.

</details>

<details>
<summary>Where does Onepa Air run?</summary>

On the Windows or Linux machine where you extract the zip; FFmpeg, ffprobe and MediaMTX run from the package on that machine.

</details>

<details>
<summary>Why can I only open the UI locally?</summary>

The public edition binds the UI and API to `127.0.0.1` only. On a server without a desktop, use an SSH tunnel to port 8080.

</details>

<details>
<summary>Can I run more than one channel or above 1080p?</summary>

Not in the public edition: the [EULA](./EULA.md) §1.2–1.3 allows one ON AIR channel at up to 1080p. Capacity beyond one ON AIR channel needs a separate commercial licence (EULA §1.3).

</details>

<details>
<summary>How do I update?</summary>

There is no in-app update or built-in backup in the public edition. Download a newer zip from [Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases/latest) and read its release notes. Installing an update means accepting the EULA in force at that time, unless stated otherwise (EULA §8).

</details>

## Support and feedback

Support is limited, with no guaranteed SLA. Report bugs in **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**. Never post tokens, passwords or personal data in public Issues. For product information visit **[onepaair.com](https://onepaair.com)**.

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

[Back to top](#top)

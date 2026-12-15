# OnepaAir — Professional Software Playout

![OnepaAir](branding/onepa-air-lockup-light.svg)

Technical names (binaries `onepa-*`, paths, `ONEPA_*` env, release assets) are unchanged until the planned identifier migration.

**Website:** https://onepaair.com

> **⚠️ EXPERIMENTAL.** All releases published in this repository are **experimental builds** taken from the ongoing alpha development line. They are provided for evaluation and testing only. They are **not** approved for unattended or production on-air use. Expect changes, rough edges and breaking updates between releases.

> **Subject to change.** While the product is experimental, everything published in this repository — binaries, assets, links, release tags, names and documentation — may be changed, renamed, moved or removed at any time without notice. The Licensor is not responsible for allocations, links, mirrors or attributions made by third parties to any of it. Names, tags and links are only considered stable from the final (non-experimental) release onwards.

## License (visible to everyone)

| Item | Value |
|------|-------|
| Type | Onepa Air **proprietary EULA** |
| Status | **Pre-applied / assigned** in the public edition |
| Limit | **1 ON AIR channel**, max **1080p**, mandatory overlay, **30 days per start**, UI/API on **127.0.0.1** only |
| Full text | **[EULA.md](./EULA.md)** |
| Short notice | **[LICENSE](./LICENSE)** |

By downloading or using the binaries in this repository you accept the [EULA](./EULA.md). Source code is **not** distributed. No License Manager is needed for the 1-channel public edition.

---

## Description

Onepa Air is professional playout software with live air, playlist control, a media library, as-run logs and an operator console. The public edition runs **one channel** at up to **1080p**. Output protocols: SRT or RTMP, one destination. The receiver must accept the outbound connection; this edition does not listen on the LAN.

---

## Versioning

Public release tags look like `public-v0.2.2_alpha.108`:

- `public-v0.2.2` — version of the public edition;
- `_alpha.108` — the development alpha the build was taken from.

Each release note names the exact source build (for example *OnepaAir v1.76.0-alpha.108*).

---

## What’s new in 1.76.0-alpha.108

The public release taken from this source build is `public-v0.2.2_alpha.108`.

- Emergency works while another action is running; if its result is unknown, a warning stays on screen until dismissed.
- A control command retried with the same request ID is normally not applied twice (best effort: in memory, cleared on restart, up to 15 minutes).
- The playlist Load dialog stays bound to its channel.
- The channel view shows the effective output format next to the configured one.
- Works with FFmpeg builds that removed `-vsync` (uses `-fps_mode`).

Public edition limits are unchanged: **1 channel**, max **1080p**, UI/API only on **127.0.0.1**, the **OnepaAir / EXPERIMENTAL** mark burned into the air output, **30 days** per start, administrator created on first start (no default password), one SRT or one RTMP destination.

`public-v0.2.1_alpha.108` was built from the same OnepaAir source version; `public-v0.2.2_alpha.108` only updates this documentation. Earlier public notes remain in [CHANGELOG.md](./CHANGELOG.md).

---

## Download

Get the latest **full runtime** from the **[Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases)** page:

| File | Contents |
|------|----------|
| `onepa-air-windows-amd64.zip` | Windows runtime (recommended) |
| `onepa-air-linux-amd64.zip` | Linux runtime (recommended) |

Each zip includes `onepa-control`, the Operator UI, MediaMTX, FFmpeg/ffprobe, config and start scripts. Use the zip. The control binary on its own does **not** include the package FFmpeg.

Check integrity with `SHA256SUMS.txt`.

---

## Install via UI (recommended)

No install scripts are required for the day-to-day path: download the runtime from GitHub Releases in the browser, extract, start, and open the web UI.

| Step | Windows | Linux |
|------|---------|-------|
| 1. Get package | Releases → `onepa-air-windows-amd64.zip` | Releases → `onepa-air-linux-amd64.zip` |
| 2. Start | Double-click `scripts\run.bat` | `bash scripts/run.sh` |
| 3. Open | http://127.0.0.1:8080/ · create the administrator on first start | same |
| 4. Stop later | `scripts\stop.bat` | `bash scripts/stop.sh` |

1. Read and accept the **[EULA](./EULA.md)** (public edition: 1 channel).
2. Extract the zip to a folder (for example `C:\OnepaAir` or `~/onepa-air`).
3. Start the application on that machine and open the browser on the same machine.
4. Create the administrator account on first start. There is no default password.

The UI and API listen only on `127.0.0.1`. This public edition has no in-app update step and no Host Admin page.

---

## Linux requirements

Minimum to install and run the Linux package:

| Item | Minimum | Recommended |
|------|---------|-------------|
| Architecture | x86_64 (amd64) | — |
| Distribution | glibc 2.28 or newer (Ubuntu 20.04+, Debian 10+, RHEL/Rocky/Alma 8+) | Ubuntu 22.04 or 24.04 LTS (tested) |
| CPU | 4 vCPU | 8 vCPU |
| RAM | 8 GB | 16 GB |
| Free disk | 40 GB (package ~400 MB + media) | 80 GB |
| GPU | Not required (software H.264 encode) | — |

Also needed:

- `bash` and an unzip tool (`sudo apt install unzip` on Ubuntu/Debian if missing);
- a browser on the same machine (the UI is loopback only; on a server without desktop use an SSH tunnel to port 8080);
- free local ports 8080, 1935, 8888, 8890 and 9997 (all bound to 127.0.0.1);
- outbound network to your one SRT or RTMP destination.

Extract with `unzip` (keeps the executable bits), then `bash scripts/run.sh`. No root and no system packages beyond the above are needed: FFmpeg, ffprobe and MediaMTX are included.

---

## Technical specification (public edition)

| Item | Value |
|------|-------|
| Product | Onepa Air |
| Status | **Experimental** (alpha builds) |
| Platforms | Windows 10/11 x64; Linux x86_64 with glibc 2.28+ (see [Linux requirements](#linux-requirements)) |
| Main target | Local evaluation on Windows or Linux |
| Output protocols | One SRT or RTMP destination |
| Maximum channels (public edition) | 1 |
| Maximum resolution | 1920×1080 |
| Interface | Browser on the same machine only (`http://127.0.0.1:8080/`) |
| License | [Proprietary EULA](./EULA.md), public edition (1 channel) |
| Support | Issues in this repository |
| Source code | Closed (not distributed) |

---

## Public edition — what is included and what happens

| On | Off until a later public release |
|----|----------------------------------|
| Local login, first-run administrator, 1 channel, library, playlists (clip and gap), Start/Stop/Take/Next/Emergency, one SRT or RTMP output, monitor, as-run, status, alerts, logs, basic settings, 17 languages | CG, client logo, EPG, schedule, live inputs, continuous output, multiple destinations, SCTE, BXF/MOS, QC, external metadata, reports, extra users, 2FA, HA, commercial licence, Host Admin, updates, backup, hardware profiles, captions |

- The **OnepaAir / EXPERIMENTAL** mark is burned into every public air output. It cannot be turned off in this edition.
- Each process start runs for **30 days**. The UI and the log warn at 24 hours and at 1 hour. At 30 days the channel stops, the server exits, and the launcher does not restart it. Start the application again to begin a new 30-day run.
- The UI and API listen only on **127.0.0.1**. SRT/RTMP output to one external destination is allowed.
- Features that are off stay closed. Later public versions may open them one at a time; the changelog records each opening.

---

## Screenshots (live UI)

These captures come from this public package, version 1.76.0-alpha.107. The public edition is one channel. The air output carries the mandatory overlay. Closed modules are not available here.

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

---

## Credits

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

Public packages are built for Windows and Linux.

---

## Support

Report bugs or ask for help in **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**.

Do not share tokens, passwords or diagnostic files containing real credentials in Issues.

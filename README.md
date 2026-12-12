# Onepa Air

Professional playout software for multi-channel linear broadcasting.

**Website:** https://onepaair.com

> **⚠️ EXPERIMENTAL.** All releases published in this repository are **experimental builds** taken from the ongoing alpha development line. They are provided for evaluation and testing only. They are **not** approved for unattended or production on-air use. Expect changes, rough edges and breaking updates between releases.

> **Subject to change.** While the product is experimental, everything published in this repository — binaries, assets, links, release tags, names and documentation — may be changed, renamed, moved or removed at any time without notice. The Licensor is not responsible for allocations, links, mirrors or attributions made by third parties to any of it. Names, tags and links are only considered stable from the final (non-experimental) release onwards.

## License (visible to everyone)

| Item | Value |
|------|-------|
| Type | Onepa Air **proprietary EULA** |
| Status | **Pre-applied / assigned** in the public edition |
| Limit | Up to **2 ON AIR channels** at the same time |
| Full text | **[EULA.md](./EULA.md)** |
| Short notice | **[LICENSE](./LICENSE)** |

By downloading or using the binaries in this repository you accept the [EULA](./EULA.md). Source code is **not** distributed. No License Manager is needed for the 2-channel public edition.

---

## Description

Onepa Air is professional playout software with live air, playlist and schedule automation, media library, CG overlays, EPG, as-run logs, an operator console and Host Admin. Main target: Windows NUC, dual 1080p @ 25 fps (AMD AMF). Output protocols: SRT, RTMP, HLS.

---

## Versioning

Public release tags look like `public-v0.1.5_alpha.104`:

- `public-v0.1.5` — version of the public edition;
- `_alpha.104` — the development alpha the build was taken from.

Each release note names the exact source build (for example *OnepaAir v1.76.0-alpha.104*).

---

## Download

Get the latest **full runtime** from the **[Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases)** page:

| File | Contents |
|------|----------|
| `onepa-air-windows-amd64.zip` | Windows runtime (recommended) |
| `onepa-air-linux-amd64.zip` | Linux runtime (recommended) |

Each zip includes `onepa-control`, the Operator UI, MediaMTX, FFmpeg/ffprobe, config and start scripts. Standalone binaries (`onepa-control-*`) are also attached for advanced users — on their own they do **not** serve the UI.

Check integrity with `SHA256SUMS.txt`.

---

## Installation

1. Download the zip for your operating system.
2. Read and accept the **[EULA](./EULA.md)** (licence already assigned for up to 2 channels).
3. Extract the zip to a folder (e.g. `C:\OnepaAir` or `~/onepa-air`).
4. Start it:
   - **Windows:** `scripts\run.bat`
   - **Linux:** `bash scripts/run.sh`
5. Open in a browser: `http://127.0.0.1:8080/`
6. **Change the access credentials on first use.**

Stop: `scripts\stop.bat` (Windows) or `bash scripts/stop.sh` (Linux).

---

## Technical specification (public edition)

| Item | Value |
|------|-------|
| Product | Onepa Air |
| Status | **Experimental** (alpha builds) |
| Platforms | Windows 10/11, Linux (Ubuntu) |
| Main target | Windows NUC, dual 1080p @ 25 fps, AMD AMF |
| Output protocols | SRT, RTMP, HLS |
| Maximum channels (public edition) | 2 at the same time |
| Interface | Browser-based operator UI (`http://127.0.0.1:8080/`) |
| License | [Proprietary EULA](./EULA.md), pre-applied (up to 2 channels) |
| Support | Issues in this repository |
| Source code | Closed (not distributed) |

---

## Support

Report bugs or ask for help in **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**.

Do not share tokens, passwords or diagnostic files containing real credentials in Issues.

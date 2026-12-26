# Public changelog — Onepa Air

Releases published in the public Onepa Air repository.

> **EXPERIMENTAL:** every release below is an experimental alpha build for evaluation and testing. Not approved for production on-air use.

> **Subject to change.** While the product is experimental, everything published in this repository — binaries, assets, links, release tags, names and documentation — may be changed, renamed, moved or removed at any time without notice. The Licensor is not responsible for allocations, links, mirrors or attributions made by third parties to any of it. Names, tags and links are only considered stable from the final (non-experimental) release onwards.

## public-v0.2.15_alpha.116 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.116 (includes the changes of alpha.115, which had no public release).
- **Emergency** really goes on air and stays until you leave it with Take or Start.
- **Library:** a video deleted from the watched folder is no longer shown as available, and comes back when the file does. Deleting only removes files inside the library folders. Cover files are no longer accepted in new playlists.
- **Folder move:** when a file cannot be copied (a full disk, for example), the source folder is kept and the error is shown. Earlier versions deleted the original anyway.
- **Media server:** MediaMTX is started again by itself if it stops working.
- **Windows package:** folders with spaces work, `stop.bat` reports its result correctly, and a second `run.bat` is refused.
- **Security:** an account marked to change its password can do nothing else until it does.
- **Linux:** stopping a child process can no longer end the control itself.
- **Low-bitrate warnings** clear by themselves when the output is good again, and watching the media folder uses much less CPU.

## public-v0.2.14_alpha.114 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.114.
- Internal test and build reliability improvements (no change to public edition behaviour).

## public-v0.2.13_alpha.113 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.113.
- Clip-boundary restarts now log the reason they were taken, to help diagnose pauses between clips.
- New opt-in setting `ONEPA_AIR_AV_TAIL_TRIM=1` (**off by default**): when a clip's audio runs longer than its video, the tail is trimmed so the join does not freeze the picture. Behaviour is unchanged unless you turn it on.

## public-v0.2.12_alpha.112 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.112.
- The setup wizard saves the channel capacity again (capped at one channel).
- Slow-tick diagnostics (lock wait and per-phase timing) in `/api/health/live` and the log.

## public-v0.2.11_alpha.111 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.111.
- Recaptured the five README screenshots from the alpha.111 public package, with a synthetic clip on air.

## public-v0.2.10_alpha.111 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.111.
- Reorganised the README around the quick start, screenshots, workflow, public-edition limits and FAQ.
- Updated screenshot captions and descriptions to match the images.

## public-v0.2.9_alpha.111 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.111.
- A partial settings update keeps every field it does not name.
- Updates and rollbacks back up settings and data files with their permissions.
- Windows updates stop playout only after the download and restart it if the data copy fails.

## public-v0.2.8_alpha.110 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.110.
- The Credits section is now collapsible.

## public-v0.2.7_alpha.110 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.110.
- The main README screenshot now links directly to the short playout tour.

## public-v0.2.6_alpha.110 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.110.
- Added a dark-mode logo, clarified the public edition overview, and added forms for bug reports and feature requests.
- Added a playout screenshot and a short tour captured in the public runtime with synthetic media.

## public-v0.2.5_alpha.110 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.110.
- Reorganized the README with download links, quick start, and public edition limits near the top.

## public-v0.2.4_alpha.110 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.110.
- Skip on a stopped channel is refused (the channel stays off air); Skip button disabled while stopped.
- In-app keyboard dialogs replace all browser pop-ups; an open dialog closes without sending if the channel or session changes.
- Alerts hide credentials, sensitive query values and SRT passphrases.
- Air command texts translated into all supported languages.

## public-v0.2.3_alpha.109 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.109.
- Air commands confirmed in an in-app dialog with channel and item; labelled transport buttons; Emergency easier to read.
- End-of-playlist fill uses the selected mode (standby or loop); hold is not offered in the public edition.
- Start scripts run a preflight check and refuse to start when FFmpeg, MediaMTX or the data folder is missing.

## public-v0.2.2_alpha.108 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.108 (same source version as `public-v0.2.1_alpha.108`).
- Documentation only: README “What’s new” updated for alpha.108 and a new “Linux requirements” section.

## public-v0.2.1_alpha.108 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.108.
- Emergency now works while another action is running; if its result is unknown, a warning stays on screen until dismissed.
- A control command retried with the same request ID is normally not applied twice (best effort: in memory, cleared on restart, up to 15 minutes).
- The playlist Load dialog stays bound to its channel.
- The channel view shows the effective output format next to the configured one.
- Works with FFmpeg builds that removed `-vsync` (uses `-fps_mode`).
- Same public edition limits: **1 channel**, max **1080p**, loopback UI/API, mandatory overlay, **30-day** run per start.

## public-v0.2.0_alpha.107 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.107.
- Public edition is now **1 channel**, max **1080p**, loopback UI/API, mandatory overlay, and a **30-day** run per start.
- Closed in this edition: CG, client logo, EPG, schedule, live inputs, continuous output, extra destinations, SCTE, reports, extra users, HA, Host Admin, and the other modules listed in the README.
- No default administrator password. Create the administrator on first start.
- README adds the product mark, the browser install table, public screenshots, and a short credits note.
- Previous public 2-channel releases are withdrawn after this release is published and verified.

## public-v0.1.7_alpha.106 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.106.
- Internal test, build and local CI improvements (no change to on-air behaviour).
- Same public edition limits: up to **2 ON AIR channels**, pre-applied EULA, full runtime zips.

## public-v0.1.6_alpha.105 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.105.
- "Subject to change" notice added to README, CHANGELOG, EULA §5, LICENSE and the package `README.txt`.
- Internal test and build stability improvements (no change to on-air behaviour).
- Same public edition limits: up to **2 ON AIR channels**, pre-applied EULA, full runtime zips.

## public-v0.1.5_alpha.104 (EXPERIMENTAL)

- **Source build:** OnepaAir v1.76.0-alpha.104.
- New tag format `public-vX.Y.Z_alpha.N`: the suffix names the development alpha the build was taken from.
- Login page and header show only the stage badge (`ALPHA 104`); the full version is in the tooltip and in Settings → About.
- Lab output tooling and diagnostics improvements (no change to default on-air behaviour).
- All public documentation (README, CHANGELOG, EULA, LICENSE) is now in English.
- Same public edition limits: up to **2 ON AIR channels**, pre-applied EULA, full runtime zips (Operator UI, MediaMTX, FFmpeg/ffprobe, config, `scripts/run.*`).

## public-v0.1.5 (full runtime)

- Zips `onepa-air-windows-amd64.zip` / `onepa-air-linux-amd64.zip` with Operator UI, MediaMTX, FFmpeg/ffprobe, config and `scripts/run.*`.
- Fixes the 404 on `http://127.0.0.1:8080/` when only the standalone `.exe` was run.
- README updated: use the zip, not just the `onepa-control-*` binary.
- Keeps the `public-2ch` bake / `public-2ch-locked` stamp plus zip content verification.

## public-v0.1.4 (first real publish — verification green)

- Linux + Windows binaries with `CapacityProfile=public-2ch`, `ReleaseChannel=release` and stamp `public-2ch-locked`.
- Verification via `--buildinfo`.
- Fixed ceiling of **2 channels / 2 ON AIR / 2 running** — cannot be changed in this edition.
- Proprietary EULA pre-applied / assigned (`EULA.md`).
- SHA-256 (`SHA256SUMS.txt`) with flat paths matching the release asset names.

## public-v0.1.3

- Binaries published; verification failed because `SHA256SUMS` listed `provenance/build-manifest.json` while the release asset is `build-manifest.json`.

## docs (EULA)

- Proprietary EULA published in `EULA.md` (visible to everyone).
- `LICENSE` notice with the pre-applied / assigned grant for up to 2 ON AIR channels.
- README with a prominent licence section and a link to the EULA.

---

> This changelog is curated by hand. It contains no internal commit messages.

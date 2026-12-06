# Changelog

All notable changes to the `ikanbot-player` skill. Format follows
[Keep a Changelog](https://keepachangelog.com/); versions are skill revisions,
not the version of `ikan-play`.

## [1.3.0] — 2026-12-06

### Added
- `ikan-play --fullscreen`: start playback fullscreen (`mpv --fs`,
  `celluloid --mpv-fs`, `vlc --fullscreen`, `ffplay -fs`).
- `SKILL.md` / `README.md` quick-start and options updated to document
  `--fullscreen`.

### Changed
- Documented Chromebook/Crostini (Debian 12) compatibility; made skill wording
  machine-agnostic and noted that PulseAudio/`pactl` routing is optional when
  unavailable.

### Verified
- Chromebook Crostini (Debian 12): page resolve/search, AES-128 HLS proxy,
  segment decode, `ffplay` playback, and fullscreen `mpv` playback.

## [1.2.0] — 2026-12-06

### Added
- Bundled the engine script `ikan-play` in the skill directory, so the skill is
  self-contained and restorable (previously only documented, not included).
- README install instructions; `SKILL.md` files table points at the repo copy.

## [1.1.0] — 2026-12-06

### Added
- `README.md` and `CHANGELOG.md` for the skill.
- `ikan-play --search TITLE`: searches ikanbot (`/search?q=…`) and prints
  matching page ids, without downloading or launching a player. Intended as the
  fast way to go from a title to a `--page` id.
- Rocky series page-id table validated: Rocky III (1982) is `482351`
  (1h38m52s, 1048 segments, `v.gsuus.com`, AES-128).

### Changed
- `SKILL.md` "Find any other title" now recommends `--search` before the raw
  `curl` recipe.
- Mirrored the skill to `~/ai/skills/ikanbot-player/` (the personal skills repo).

### Verified
- `--search 洛奇4` → `450216 洛奇4 1985`.
- Rocky III playback through the proxy: `time-pos` advanced `+2.00s in 2s`,
  audio on the Bluetooth sink, cache filling normally.

## [1.0.0] — 2026-12-06

### Added
- Initial skill documenting `~/.local/bin/ikan-play` end to end:
  - page/token/API resolution, playlist rewriting, prefetch and disk cache;
  - AES-128 decryption and fake-PNG stripping;
  - `--start` seeking and in-player seeking;
  - PulseAudio sink-pinning diagnosis ("frozen on one frame") and the
    `move-sink-input` fix, cross-referenced with `bt-spa3609-autoconnect`;
  - `--sink`, `--port`, `--prefetch`, `--no-play`, `--debug` usage;
  - CDN pin check/apply/undo for `play.ly166.com`;
  - troubleshooting table and a new-source validation recipe;
  - data-volume estimates and cache behavior.

### Background — tool history before the skill
These changes to `~/.local/bin/ikan-play` predate the skill and are recorded
here for context:

- **0.3.0** — support absolute segment URLs and AES-128 HLS (Rocky II/III).
- **0.2.0** — `--start`, `--debug` (+ mpv IPC socket), automatic audio-sink
  routing, `--sink`.
- **0.1.0** — local prefetch proxy: rewrite playlist, 8 parallel workers,
  24-segment window, fake-PNG strip, Range/206, disk cache; `/etc/hosts` pin
  to the fast China Mobile node.

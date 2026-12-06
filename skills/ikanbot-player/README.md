# ikanbot-player

An OpenCode skill for watching movies from **ikanbot.com** smoothly via
`~/.local/bin/ikan-play`.

The skill is loaded automatically when you ask to play an ikanbot title, report
that a video is stuttering or frozen on one frame, or want to jump to a
timestamp. Codex/OpenCode finds it at `~/.config/opencode/skills/ikanbot-player/`.

Verified on Linux Mint and on a Chromebook (Crostini, Debian 12 container).

## What it solves

ikanbot serves HLS from a network of third-party video CDNs. Playback in a
browser stutters because:

1. **Slow CDN node** — `play.ly166.com` can resolve to a US node at
   ~63–150 KB/s while the film needs ~173 KB/s. A fast China Mobile node is
   pinned in `/etc/hosts`.
2. **One-at-a-time fetching** — the browser pulls segments serially. The proxy
   downloads 8 in parallel and keeps a 24-segment look-ahead.
3. **Fake PNG header** — every `.ts` segment starts with a tiny 28×28 PNG so the
   CDN can pretend it serves images. The real MPEG-TS begins after `IEND`.
4. **AES-128 encryption** — newer sources (Rocky II and later) encrypt segments
   and use absolute URLs. The proxy fetches the key and decrypts server-side.
5. **Audio-sink pinning** — PulseAudio remembers each app's last sink. A dead or
   suspended sink freezes the audio clock, and mpv (Celluloid) uses the audio
   clock as its master clock, so the video freezes on one frame. The proxy
   re-routes the player's stream to the real default sink.

## Requirements

- Python 3 with `cryptography` (AES-128 decryption)
- A player: `mpv` → `celluloid` → `vlc` → `ffplay` (`mpv` recommended for pause/seek/fullscreen controls)
- Optional: `ffmpeg`/`ffprobe` for validating a new source
- Optional (Linux desktop/PulseAudio): `pactl` for automatic audio-sink routing; skipped when unavailable (e.g. some Chromebook/Crostini setups)

## Quick start

```bash
ikan-play --page 482351                 # Rocky III (1982)
ikan-play --page 482351 --start 45:00   # jump to 45:00
ikan-play --page 482351 --fullscreen    # fullscreen playback
ikan-play --search 洛奇4                # list matching page ids
ikan-play --page 488258 --port 8851     # second movie on another port
```

Stop a detached run before starting another one on the default port:

```bash
pkill -x celluloid
pkill -f '^python3 /home/cerfly/.local/bin/ikan-play'
```

## Skill layout

```
ikanbot-player/
├── SKILL.md       # the actual skill (trigger conditions + full playbook)
├── README.md      # this file (for humans; not loaded by the agent)
├── CHANGELOG.md   # version history
└── ikan-play      # the engine the skill drives (single Python file)
```

`SKILL.md` is the only file OpenCode reads. It contains the commands, the frozen
frame diagnosis, the troubleshooting table, the CDN-pin procedure, and the
new-source test recipe.

### Install the engine

The repo copy is authoritative; the running copy lives at
`~/.local/bin/ikan-play` (on `PATH` via the `ikan` alias):

```bash
install -m 755 skills/ikanbot-player/ikan-play ~/.local/bin/ikan-play
python3 -m py_compile ~/.local/bin/ikan-play
```

After editing the repo copy, re-run the install line so the two stay in sync
(or symlink `~/.local/bin/ikan-play` to the repo file instead).

## Known page IDs

| Title | Year | Page id |
|---|---|---|
| 洛奇 / Rocky | 1976 | 798848 |
| 洛奇2 / Rocky II | 1979 | 488258 |
| 洛奇3 / Rocky III | 1982 | 482351 |
| 洛奇4 / Rocky IV | 1985 | 450216 |
| 洛奇5 / Rocky V | 1990 | 404088 |
| 洛奇6 / Rocky Balboa | 2006 | 418111 |

Search results contain mislabeled duplicates (e.g. `865064` is tagged "洛奇2
1976"). Pick the entry whose year matches the film.

## How it works in one minute

```
page id ──> scrape token ──> /api/getResN ──> real .m3u8
                                                  │
                     ┌────────────────────────────┘
                     ▼
          local proxy (127.0.0.1:8850)
          ├─ rewrite playlist -> local seg URLs
          ├─ prefetch 8 workers × 24 segments
          ├─ AES-128 decrypt + strip fake PNG + size check
          ├─ cache ~/.cache/ikan-play/<hash>/NNNN.ts
          └─ serve with HTTP Range/206
                     │
                     ▼
             Celluloid / mpv / VLC / ffplay
```

The player only ever talks to `localhost`, so CDN jitter never reaches it.
Seeking re-centers the prefetch window; re-watching is served from disk.

## Maintenance

| Task | Command |
|---|---|
| Check the CDN pin | `grep -A2 'BEGIN ikan-cdn-pin' /etc/hosts` |
| Remove the pin | `sudo sed -i '/# BEGIN ikan-cdn-pin/,/# END ikan-cdn-pin/d' /etc/hosts` |
| Clear cache | `rm -rf ~/.cache/ikan-play` |
| See what's cached | `du -sh ~/.cache/ikan-play/*` |
| Edit the tool | `~/.local/bin/ikan-play` (one Python file) |
| Re-check syntax | `python3 -m py_compile ~/.local/bin/ikan-play` |

When a new source fails, run the "Testing a new source" recipe in `SKILL.md`
before changing code. Only `METHOD=NONE` and `METHOD=AES-128` are supported; a
new encryption method will raise `unsupported HLS encryption`.

## Data usage

Each segment is downloaded once. Total data equals the film's size (Rocky II
≈ 0.62 GB, Rocky I ≈ 1.3 GB). The only overhead is the prefetch window ahead of
where you stop (≈ 15–45 MB), so use `--prefetch 8` on a metered link. Rewatch
and seek-back are free thanks to the disk cache.

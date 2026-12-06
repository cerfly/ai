---
name: ikanbot-player
description: "Use when the user wants to watch a movie/TV episode from ikanbot.com / 爱看机器人 / 爱看机器人搜索, or reports video stuttering / pauses / frozen on one frame / 卡顿 / 播不动 / 只出一帧 / no sound while watching, or wants to jump to a timestamp (--start), or asks to play the Rocky series / 洛奇. Drives ~/.local/bin/ikan-play (verified on linuxmint and Chromebook Crostini/Debian 12): resolves /play/<id> to the real HLS, prefetch proxy on 127.0.0.1:8850, fake-PNG strip, AES-128 decrypt, optional CDN /etc/hosts pin, auto audio-sink routing when PulseAudio/pactl is available. NOT YouTube (use youtube-summarize) and NOT library sites."
---

# ikanbot playback (ikan-play)

`~/.local/bin/ikan-play` is the working solution for smooth ikanbot playback.
It exists because the site's video CDN (`play.ly166.com`, `v.gsuus.com`,
`vod.lyhuicheng.com`, …) is slow/flaky, pads every segment with a fake PNG
header, and some sources are AES-128 encrypted. Verified on the original
linuxmint desktop and on a Chromebook (Crostini, Debian 12 container) using
`mpv`/`ffplay`.

**Reach for this skill when playback stutters. The fix is almost always audio
routing, not the video pipeline — see "frozen on one frame".**

## Quick start

```bash
ikan-play --page 482351                 # Rocky III (1982), start at 0:00
ikan-play --page 482351 --start 45:00   # jump to 45 min
ikan-play --page 482351 --fullscreen    # fullscreen playback
ikan-play --page 488258 --port 8851     # another movie while one is playing
```

`ikan-play` = `~/.local/bin/ikan-play` (optionally aliased in `~/.bashrc`). The
player is auto-picked: **mpv → celluloid → vlc → ffplay** (use whichever is
installed; `mpv` is recommended for pause/seek controls).

Only one proxy can own a given port (default 8850). Before starting another
movie, stop the old one:

```bash
pkill -x mpv ffplay vlc celluloid 2>/dev/null || true
pkill -f "$HOME/.local/bin/ikan-play" 2>/dev/null || true
```

Detached/background runs don't receive your terminal's Ctrl-C, so use the
`pkill` lines above.

## Known page IDs

Search results can contain mislabeled duplicates — pick by year.

| Title | Year | Page id |
|---|---|---|
| 洛奇 / Rocky | 1976 | 798848 (`865064` is a mislabeled dup) |
| 洛奇2 / Rocky II | 1979 | 488258 |
| 洛奇3 / Rocky III | 1982 | 482351 |
| 洛奇4 / Rocky IV | 1985 | 450216 |
| 洛奇5 / Rocky V | 1990 | 404088 |
| 洛奇6 / Rocky Balboa | 2006 | 418111 |

Durations seen: Rocky II ≈ 1h58m, Rocky III ≈ 1h38m52s (1048 segments).

## Find any other title

Fastest: use the built-in search (lists page ids, no playback):

```bash
ikan-play --search 洛奇4
#   450216  洛奇4 1985
```

Then play the id with `--page`. Manual fallback:

```bash
curl -s -A "Mozilla/5.0" "https://www.ikanbot.com/search?q=%E6%B4%9B%E5%A5%873" \
  | grep -oE '/play/[0-9]+[^<]*' | head
```

The search form is `GET /search?q=<urlencoded title>` (`keyword`/`wd` do not
work). `/play/<digits>` alone is enough — `--page` also accepts a bare id, a
full URL, or a hostname. Prefer the entry whose `title year` matches the film
you mean.

## How it works (one paragraph)

`--page` scrapes `current_id` / `e_token` / `mtype`, builds the API token from
the id's last 4 digits, calls `/api/getResN`, and takes the URL after `$` as the
m3u8. The proxy fetches the playlist, reads `#EXTINF` durations, resolves
relative **and** absolute segment URLs, downloads the AES-128 key and drops the
`#EXT-X-KEY` tag. A ThreadPoolExecutor (8 workers) prefetches a rolling window
of 24 segments; each segment is AES-CBC-decrypted (IV from tag, else media
sequence), fake-PNG-stripped at `IEND`, size-checked, and cached atomically at
`~/.cache/ikan-play/<md5(m3u8)>/NNNN.ts`. A local ThreadingHTTPServer serves the
rewritten playlist and `/seg/NNNN.ts` with HTTP Range/206. The player only ever
talks to `127.0.0.1`.

Seeking (`--start` or dragging) re-centers the prefetch window on the requested
segment; the player is passed `--mpv-start` / `--start` / `--start-time`
according to player. Cache means a rewatch or seek-back costs zero data.

## Options

```bash
ikan-play --page ID
  --search TITLE    search ikanbot, print page ids, exit (no playback)
  --start TIME      seconds, MM:SS or HH:MM:SS; prefetcher jumps there too
  --port N          local port (default 8850)
  --prefetch N      segments ahead (default 24; lower = less burst/data)
  --workers N       parallel downloads (default 8)
  --player NAME     mpv | celluloid | vlc | ffplay
  --sink NAME       force a PulseAudio sink (default: system default)
  --fullscreen      start the player in fullscreen (mpv/celluloid/vlc/ffplay)
  --no-play         start proxy only, print the URL (testing)
  --debug           log every request + expose /tmp/ikan-play-mpv.sock
```

## Frozen on one frame / "it's not playing"

This is the #1 failure and it is **audio**, not network. PulseAudio pins each
app to its last sink; if that sink is dead/suspended, audio consumes no
samples, and mpv uses the audio clock as master, so `time-pos` freezes while
the video sits on one decoded frame. `ikan-play` already mitigates it: it
un-suspends the default sink, sets `PULSE_SINK`, and a 12 s watchdog
(`fix_audio_route`) moves the player's new sink-input onto that sink.

If it still freezes, check and fix manually:

```bash
pactl info | awk -F': ' '/Default Sink/{print $2}'
pactl list sinks short | grep -E 'bluez|analog'
pactl list sink-inputs | awk '/Sink Input #/{i=$3} /Sink:/{s=$2} /application.name = "io.github.celluloid/{print i,s}'
pactl move-sink-input <INDEX> bluez_sink.41_42_61_CA_76_1B.a2dp_sink
```

The Philips SPA3609 is zero-button dual-mode: plugged into a **data** USB port
it becomes a USB sound card and its Bluetooth radio is off. See the
`bt-spa3609-autoconnect` skill for that (USB power-only port = Bluetooth mode).

## Prove playback is advancing

Launch with `--debug`, then query the mpv IPC socket:

```bash
python3 - <<'EOF'
import socket,json,time
p='/tmp/ikan-play-mpv.sock'
def q(k):
    s=socket.socket(socket.AF_UNIX);s.settimeout(4);s.connect(p)
    s.sendall((json.dumps({"command":["get_property",k]})+"\n").encode())
    b=b""
    while b"\n" not in b: b+=s.recv(65536)
    s.close(); return json.loads(b.split(b"\n",1)[0]).get("data")
a=q("time-pos"); time.sleep(2); b=q("time-pos")
print(f"time-pos {a:.2f} -> {b:.2f} ({b-a:+.2f}s in 2s)  pause={q('pause')}")
EOF
```

`+2.00s in 2s` = playing. `+0.00s` with `pause=False` = audio-clock stall (see
above) or proxy waiting on a segment. Check the log:

```bash
grep -aE 'audio:|proxy:|player:|retry|short segment|unsupported' /tmp/opencode/*.log | tail
```

## Troubleshooting table

| Symptom | Cause / fix |
|---|---|
| `Connection refused` in the player | Proxy already exited (it exits when the player does). Restart `ikan-play`. |
| `Address already in use` | Old proxy still on 8850. `pkill -f '^python3 /home/cerfly/.local/bin/ikan-play'`. |
| One frame, not playing | Audio sink pinned/suspended → move sink-input, or force `--sink`. |
| No sound, video advances | Wrong sink or speaker in standby; force the BT sink explicitly. |
| Constant buffering | CDN picked a slow node → check `/etc/hosts` pin. |
| `unsupported HLS encryption` | New METHOD (e.g. SAMPLE-AES); only `NONE`/`AES-128` supported. |
| `no segments found` | Playlist is a master playlist (`#EXT-X-STREAM-INF`); resolver needs the media playlist, or the page id is wrong. |
| Segment 404 / `Not Found` | Don't prepend `base` blindly; the code already uses `urljoin`. Check the source m3u8 directly. |
| `Cannot load libcuda.so.1` | Harmless on Intel Iris Xe; VAAPI decoding works. |

## Testing a new source before launching a player

```bash
# 1. does the page resolve?
python3 - <<'EOF'
import importlib.util, importlib.machinery
l=importlib.machinery.SourceFileLoader("ikanplay","/home/cerfly/.local/bin/ikan-play")
m=importlib.util.module_from_spec(importlib.util.spec_from_loader("ikanplay",l)); l.exec_module(m)
print(m.resolve_m3u8_from_page("https://www.ikanbot.com/play/482351"))
EOF

# 2. start proxy only
ikan-play --page 482351 --port 8880 --no-play --debug &

# 3. playlist + one decrypted segment + decode check
curl -s http://127.0.0.1:8880/play.m3u8 | head
curl -s http://127.0.0.1:8880/seg/0000.ts | xxd | head -1   # must start with 4740 (0x47 TS sync)
ffprobe -v error -show_entries stream=codec_name,width,height -of default=nw=1 \
  http://127.0.0.1:8880/play.m3u8
```

A valid segment starts with `47 40 11 10` (MPEG-TS sync `0x47` plus PAT). If it
starts with `89 50 4e 47` the fake PNG was not stripped; if it is
`Not Found`, the URL joining is wrong.

## CDN pin (/etc/hosts)

`play.ly166.com` has a fast China Mobile node `36.151.192.42` (~538 KB/s) and a
slow US node `23.226.67.162` (~63–150 KB/s); the film needs ~173 KB/s.

```bash
grep -A2 'BEGIN ikan-cdn-pin' /etc/hosts        # check
getent hosts play.ly166.com                     # should be 36.151.192.42
```

If missing, re-add the managed block:

```
# BEGIN ikan-cdn-pin
36.151.192.42 play.ly166.com
# END ikan-cdn-pin
```

Undo (safe; DNS takes over):

```bash
sudo sed -i '/# BEGIN ikan-cdn-pin/,/# END ikan-cdn-pin/d' /etc/hosts
```

The newer sources (`v.gsuus.com`, `vod.lyhuicheng.com`) are not covered by this
pin.

## Data volume / cache

- Each segment is downloaded exactly once; the proxy does not re-fetch for the
  player. Localhost traffic does not count against internet quota.
- Total cost = the movie's size: Rocky II ≈ 0.62 GB, Rocky III ≈ 0.5 GB
  (rough), Rocky I ≈ 1.3 GB.
- Extra vs. plain streaming: at most one prefetch window ahead of where you
  stop (24 segments ≈ 15–45 MB); abandoned seeks waste up to one window each.
- Rewatch / seek-back is free (disk cache). Clear with
  `rm -rf ~/.cache/ikan-play` (hash dirs are per-m3u8, so movies don't collide).
- Metered link: `--prefetch 8` reduces the burst.

## Files

| Path | Role |
|---|---|
| `~/.local/bin/ikan-play` | the running tool (single Python file, needs `cryptography` for AES) |
| `skills/ikanbot-player/ikan-play` | repo copy / source of truth; install with `install -m 755 … ~/.local/bin/ikan-play` |
| `~/.cache/ikan-play/<hash>/NNNN.ts` | cached clean segments |
| `/etc/hosts` `# BEGIN ikan-cdn-pin` | fast-node pin for `play.ly166.com` |
| `~/.bashrc` | `alias ikan='ikan-play'` |
| `/tmp/ikan-play-mpv.sock` | mpv IPC (only with `--debug`) |

## Gotchas

- The proxy exits when the player exits if launched in the foreground; for a
  persistent proxy use `--no-play`, or launch detached with `setsid nohup … &`.
- Two instances on the same port: second fails to bind. Use `--port`.
- `--start` prevents the 0:00 prefetch, so a seek is fast but the beginning is
  not cached until you play it.
- Don't edit `/etc/hosts` while a download is in flight; restart the proxy
  afterwards.
- Keep changes consistent with the existing file: single-file Python, no new
  dependencies beyond `cryptography`.

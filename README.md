# muse-tui

Terminal player for the Muse library (cliamp-style layout, live FFT visualizer).

Reads `~/.config/muse-player/library.db` read-only (override with `--db` or `$MUSE_DB`).
Sources (Tab): All Songs, Muse playlists (manual + smart), then one auto playlist per genre, artist or album
(`m` switches the grouping). `S` sorts every list: Default, Title, Artist, Album, Year, Length, Added.
Playing a track snapshots that list as the queue, so regrouping/sorting never breaks playback (the queue follows the sort).
Grouping, sort, visualizer, volume, shuffle and repeat are remembered in `~/.config/muse-tui/state.json`.
Audio: ffmpeg decodes → oto plays via PulseAudio/PipeWire. Needs `ffmpeg` and `sqlite3` on PATH.

Build: `go build -o muse-tui . && install -m755 muse-tui ~/.local/bin/`

## Scripts

- `scripts/muse-scan`: builds the library muse-tui reads, so you don't need the Muse player itself.
  Scans `~/Music` (plus any folders listed one per line in `~/.config/muse-player/folders.txt`,
  or the folders you pass as arguments), reads tags with `ffprobe`, and writes
  `~/.config/muse-player/library.db` (or `$MUSE_DB`). Re-run it after adding music; songs on an
  unmounted drive are kept. Needs `python3` and `ffmpeg`.
- `scripts/muse-launch`: runs `muse-scan`, then opens muse-tui, keeping the window open on errors.
  Handy for a keybind, e.g. Hyprland `bind = SUPER SHIFT, M, exec, kitty ~/.local/bin/muse-launch`.

Install: `install -m755 scripts/muse-scan scripts/muse-launch ~/.local/bin/`

## App launcher entry

`muse-tui.desktop` adds "Muse (Terminal)" to app launchers (opens `muse-launch` in kitty, window class `muse-tui`).
Install it with the full path filled in, since launchers don't always have `~/.local/bin` on PATH:

```sh
sed "s|-e muse-launch|-e $HOME/.local/bin/muse-launch|" muse-tui.desktop > ~/.local/share/applications/muse-tui.desktop
```

Keys: Space play/pause · Enter play · n/p next/prev · ←/→ seek 5s (H/L 30s) · +/- volume ·
s shuffle · r repeat (off/all/one) · v/V visualizer (Bars, Peaks, Mirror, Dots, Wave) ·
Tab/[ ] source · m/M grouping · S sort · / search · o jump to playing · x stop · q quit

Media keys: muse-tui registers as an MPRIS player (`org.mpris.MediaPlayer2.muse`), so `playerctl`
(and the XF86Audio* binds) can play/pause, skip, seek and stop it.

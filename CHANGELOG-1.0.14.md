# Music Plus 1.0.14 - Instant Publish & ytm-rs Enhancements

## Instant Local Publish (0s CI wait)
- Added `Publish.ps1` and `Publish.cmd` at repository root:
  - Automatically compares `source/MusicPlus.csproj` version against latest GitHub Release tag (`gh release view --json tagName`) and auto-bumps patch version when needed.
  - Synchronizes version across `source/MusicPlus.csproj` and `.github/workflows/build.yml`.
  - Runs portable tests, builds compact Windows x64 ZIP + `.sha256` locally (supports `-Version`, `-Message`, `-NoPush`, `-ReleasesRepo`).
  - Commits source changes (excluding `dist/` binaries), pushes `origin main`, and creates/uploads GitHub Release assets immediately (`gh release create` / `gh release upload --clobber`).
- Updated `.github/workflows/build.yml` to skip CI build/test/upload when a pushed tag already has release assets on GitHub.

## New Playback, Lyrics & Desktop Features (adapted from ytm-rs)
- **SponsorBlock**: Auto-skips non-music segments (intro, outro, sponsor, music_offtopic, selfpromo, interaction) in MVs via SponsorBlock public API (toggleable in Settings).
- **Word-by-word karaoke lyrics & timing offset**: Supports Enhanced LRC `<mm:ss.xx>` word-level highlighting with fallback to line-by-line, plus per-app lyrics timing offset (`-2000 ms` to `+2000 ms` in Settings).
- **Playback speed & A-B Repeat**: Speed selector (`0.5x`–`2.0x`) in Settings; `Ctrl+Shift+A` / `Ctrl+Shift+B` / `Ctrl+Shift+X` for A-B Repeat.
- **Mini Player (`Ctrl+M`)**: Lightweight always-on-top WPF window with drag-move and transport controls.
- **Global Media Hotkeys**: System-wide `Ctrl+Alt+Space` (Play/Pause), `Ctrl+Alt+Left` (Previous), `Ctrl+Alt+Right` (Next) via Win32 `RegisterHotKey` (toggleable in Settings).
- **Taskbar Thumbnail Buttons & Tray Click**: Added Prev / Play-Pause / Next buttons on Windows Taskbar preview and optional left-click on tray icon to Play/Pause.
- **Custom HTTP/HTTPS Proxy**: Optional proxy URL in Settings (`http://host:port`).

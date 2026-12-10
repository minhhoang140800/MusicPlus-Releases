# Music Plus 1.0.15 - Auto-advance fix & cleaner Settings

- **Fixed auto-advance at end of track**: When SponsorBlock skips an outro segment reaching the end of a song, MusicPlus now advances directly to the next track instead of seeking to EOF. Added an EOF fallback guard if Windows `MediaPlayer` stalls at the end of a track without firing `MediaEnded`.
- **Cleaner Settings**: Removed Audio quality, Playback speed, and Custom HTTP/HTTPS proxy controls from Settings (defaults preserved: High quality, 1.0x speed, system proxy).
- **Instant Publish**: Includes `Publish.ps1`, `Publish.cmd`, and CI tag-asset skip check in `.github/workflows/build.yml`.

# Music Plus 1.0.13 - Free/signed-out playback, smaller footprint, 2026-11-27

## Free and signed-out playback

Cause (reproduced live): YouTube's media servers require a content-bound PO token for
non-Premium audio. Without `pot=`, googlevideo returns HTTP 403 at byte 1,048,576 for every
client tested (WEB_REMIX, IOS, ANDROID_VR, TV_SIMPLY; TV/WEB/MWEB/WEB_SAFARI gave no usable URL).
Premium (itag 141) is not gated and is unchanged.

- After the first 403 at the audio download stage for an account that never received itag 141,
  the existing one-retry recovery re-resolves with a PO token. The account scope hash is
  remembered in settings so later sessions use the token immediately.
- The token is minted by BotGuard in a hidden, cookie-less WebView2 controller on
  `https://www.youtube.com/robots.txt` (flow adapted from LuanRT/BgUtils, MIT). No Node, no
  extra binary. The token is bound to the video ID, appended as `pot=` and sent in
  `serviceIntegrityDimensions`. Minting after start-up takes ~30 ms; the helper closes after
  10 idle minutes. Tokens and URLs are never logged.
- PO-token URLs download as 1 MiB `&range=` chunks with four requests in flight; a single long
  response was throttled to ~60 KB/s (64-91 s per song) in the same live run.

Live Windows run (`windows.exe --live-free`, temporary signed-out Store): 3/3 tracks hit the
cutoff once, then downloaded completely, remuxed and played muted in WPF in 1.7-4.3 s each.
Premium regression (`--live-playback-account`, isolated encrypted session copy): 2/2 itag 141
tracks unchanged, no token used. A signed-in Free account was not available for testing.
YouTube can change BotGuard or the token rules at any time.

## Footprint and fixes

- Startup removes the legacy unused `video` WebView2 profile and trims HTTP/code/shader/
  service-worker caches of the sign-in profile (cookies kept). Clear unused cache does the same.
  Sign out deletes the sign-in profile completely.
- Lyrics: ANDROID_MUSIC lyrics responses are now 0.6-1 MB (frameworkUpdates templates), so the
  512 KB cap made every song log `mobile unavailable | IOException`. The mobile path now allows
  3 MiB; LRCLIB keeps 512 KB. HTTP status is logged on failure.
- The audio engine is started with a relative script path: QuickJS read the absolute path in the
  ANSI code page, so installs/tests under non-ASCII folders failed with "The pipe has been ended".

## New settings and shortcuts

- Audio quality: High (default, up to 256 kbps with Premium) or Normal (128 kbps, ~half data).
- Audio cache limit: 64/128/256 (default)/512 MB.
- Even out loudness between songs (default on): uses `playerConfig.audioConfig.loudnessDb`,
  gain bounded 0.3-1.5 and never above full volume; values stored in `loudness113.txt` (max 3000).
- Sleep timer: Off/15/30/45/60/90/120 min, pauses playback.
- Shortcuts outside text boxes: Ctrl+Left/Right previous/next, Shift+Left/Right seek 5 s,
  Ctrl+Up/Down volume.

## Tests

243 portable (net8) and 243 net48 checks, 40 Windows checks, `--live-free`, `--live-playback-account`,
`--live-lyrics [--account]` and `--settings-ui <png>` passed on Windows 11.

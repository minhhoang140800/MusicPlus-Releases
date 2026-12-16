# MusicPlus 1.0.22

- Fix: every song failed with "YouTube still rejected playback (HTTP 403)" since 2026-12-16.
  YouTube retired player `b559f50c` (STS 20770); the bundled signature/n decoder is now
  regenerated from the current player `1ba5f3ca` (STS 20801).
- Premium accounts no longer keep the PO-token mode that 1.0.20/1.0.21 switched on after
  those 403 errors; it is cleared automatically on the first Premium stream.

Validated on Windows: live playback with a Premium account (itag 141) and signed-out
playback with PO token (3/3 songs), Windows smoke checks, package verification.

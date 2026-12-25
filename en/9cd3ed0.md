# QuixPOS Changelog — `9cd3ed0`

- **Commit:** `9cd3ed0fe89e795d10f48b5a35f13931e9b523c3` (`9cd3ed0`)
- **Date:** 2026-12-25

## Short Summary

Added multi-image tile crossfading

## Summary

Added multi-image synchronization and smooth crossfading for category and article catalog tiles. Multiple pictures per item are grouped by aspect ratio so mismatched orientations are skipped, stored locally across a seamless database upgrade, and cycled with randomized crossfade timing so neighboring tiles transition naturally out of phase without flicker.

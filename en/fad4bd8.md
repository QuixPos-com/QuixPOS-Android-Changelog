# QuixPOS Changelog — `fad4bd8`

- **Commit:** `fad4bd82b06ffe9326e6feffd72e5a9123d88869` (`fad4bd8`)
- **Date:** 2026-12-25

## Short Summary

Added optional embedded Android sync server

## Summary

Added an optional built-in QuixPOS server on Android (`arm64-v8a` and `x86_64`) that can be enabled in Sync Settings (off by default). When active, POS synchronization calls the embedded `/api/v1` endpoints and live events directly in-process over JNI without authentication or network sockets, while an automatic QuixPOS Mgmt (`/`) bookmark tab opens pre-authenticated over loopback. Sync Settings also added a Full Network Listen Mode toggle, configurable HTTP port, and a live server status card showing local/LAN URLs, VFS size and file count, database and storage usage, and quick Refresh and Restart controls, with the embedded SQLite engine and data directory isolated from the POS database.

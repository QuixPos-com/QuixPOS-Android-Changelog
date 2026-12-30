# QuixPOS Changelog — `d8c0bd2`

- **Commit:** `d8c0bd262a33a510bed9a1a42ca1cc3a78085897` (`d8c0bd2`)
- **Date:** 2026-12-30

## Short Summary

Added first-open setup dialog (internal server, admin invite PIN, Demo TSE) and updated embedded server with FinTS 3.0 banking, OpenRouter balance warnings, improved AI vision/image tools, and performance upgrades

## Summary

Added a first-open setup dialog shown on fresh installs. On Android, toggling the internal server enables the built-in QuixPOS server with full LAN listening (`0.0.0.0`) and mDNS discovery (`quixposserver.local`), precreates the entered company in the embedded backend, and generates a one-time 6-digit admin invite PIN displayed together with the server's LAN addresses (with one-tap copy buttons) so an admin account can be registered from any browser via "Register with PIN". Also added a Demo TSE toggle on both Android and Web that automatically configures and binds the sandbox Cloud TSE (`tse.quixpos.com:20001`) with a generated demo cash-register serial.

Updated the embedded QuixPOS server and QuixPOS Mgmt interface with FinTS 3.0 bank account setup and Banking settings, invite PIN management and PIN registration login, OpenRouter key balance display in settings with a low-balance warning under $1 in AI chat, full cost tracking across paid tools, vision, Serper search, and voice transcription, updated AI presets (default LLM `tencent/hy4.1-flash`, configurable vision model defaulting to `gemma-4-31b-it` at 1536px), checkerboard transparency rendering and enhanced image optimization tools, a wider default chat drawer, improved Telegram bot status/media handling, alphanumeric sorting for variant subarticles in article tiles, unsaved-change save icons in settings, and database indexes for faster scaling queries.

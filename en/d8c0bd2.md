# QuixPOS Changelog — `d8c0bd2`

- **Commit:** `d8c0bd262a33a510bed9a1a42ca1cc3a78085897` (`d8c0bd2`)
- **Date:** 2026-12-29

## Short Summary

Added first-open setup dialog with internal server bootstrap, admin invite PIN, and Demo TSE toggle

## Summary

Added a first-open setup dialog shown on fresh installs. On Android, toggling the internal server enables the built-in QuixPOS server with full LAN listening (`0.0.0.0`) and mDNS discovery (`quixposserver.local`), precreates the entered company in the embedded Rust backend, and generates a one-time 6-digit admin invite PIN displayed together with the server's LAN addresses (with one-tap copy buttons) so an admin email/password account can be registered from any browser via "Register with PIN". Also added a Demo TSE toggle on both Android and Web that automatically configures and binds the sandbox Cloud TSE (`tse.quixpos.com:20001`) with a generated demo cash-register serial.

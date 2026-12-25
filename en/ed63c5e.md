# QuixPOS Changelog — `ed63c5e`

- **Commit:** `ed63c5ec9405707e718a061405c53ede5e41ada7` (`ed63c5e`)
- **Date:** 2026-12-22

## Short Summary

Enabled trust for local HTTPS bookmark certificates

## Summary

Enabled automatic self-signed HTTPS certificate trust (including hostname mismatches after `.local` to LAN IP resolution) for local network, loopback, and `.local` hosts in Android website bookmark views and metadata lookups.

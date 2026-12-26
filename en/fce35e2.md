# QuixPOS Changelog — `fce35e2`

- **Commit:** `fce35e281b3c5f3040565189a2eeea4f6ede566a` (`fce35e2`)
- **Date:** 2026-12-26

## Short Summary

Fixed embedded order upstream HTTP 403, removed Mandant ID from Sync Status, and showed the backend build version

## Summary

Omitted `mandantId` on `embedded://` sync API calls (`submitOrder`, `fetchOrders`, `fetchCustomers`, and customer-display endpoints) so the embedded server always scopes to its active local company instead of rejecting orders with HTTP 403 when a stale or mismatched `mandantId` was stored, and surfaced lowercase `error` messages from backend responses. Removed the `Mandant ID` row from the Sync Status dialog and replaced the JTL-POS protocol version (`1.10.12.0`) with the backend build version reported in `/api/v1/init`'s `backend` metadata.

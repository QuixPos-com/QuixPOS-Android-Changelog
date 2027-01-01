# QuixPOS Changelog — `bca9e0c`

- **Commit:** `bca9e0cfbca9853bbc9f5a47092d0da1effc704f` (`bca9e0c`)
- **Date:** 2027-01-01

## Short Summary

Added an internal line note input ("Note - not on receipt") to the add/edit line item dialogs and kept it out of printed receipts and the order-level note

## Summary

- **Internal line note input:** Added a **Note - not on receipt** (`Notiz - nicht auf dem Beleg`) field directly below **Name on receipt** in both the **Add line item** (`CustomLineItemDialog`) and **Edit receipt item** (`ReceiptLineEditDialog`) fullscreen dialogs across portrait and landscape layouts.
- **Sync without leaking to the receipt or order header:** Trimmed notes are saved on each line and synced upstream as `orderItems[].note` (`POST /api/v1/order`). Scoped `resolveReceiptNote()` in `receiptRepository.js` to `tse-custom-signature` lines only so regular line notes stay per-line instead of leaking into the order-level note. Receipt printing remains unchanged.
- **Screenshots:** Regenerated the 14 dark and light Playwright baseline screenshots for `dialog-custom-line` and `dialog-receipt-line-edit`.

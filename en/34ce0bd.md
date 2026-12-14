# QuixPOS Changelog — `34ce0bd`

- **Commit:** `34ce0bd9ac7ee7efcccfb2a106a8555934dd832a` (`34ce0bd`)
- **Date:** 2026-12-12

## Summary

Added virtual numeric keypads to the cash balance confirmation dialog (`Kassenbestand bestätigen`) and Admin PIN prompts (app-bar Admin unlock and passive Kundendisplay unlock), and switched `Summe glätten` and `Bar abschließen` (`Gegeben`) number entry to 2-decimal floating-comma (cent-shift) mode.

## Changes

- **Shared Numeric Keypad (`PosKeypad`)**: Extended `src/ui/PosKeypad.js` with optional `fillWidth`, `showDecimal`, `showDoubleZero`, `onSubmit` / `submitLabel`, `disabled`, and per-key `testID` props while keeping existing layouts unchanged.
- **Cash Balance Confirmation Keypad**: Added a touch numeric keypad panel to `src/features/pos/CashCountDialog.js` (positioned beside the two-column `Scheine` | `Münzen` grid on wide screens and below on narrower screens) with active-field highlighting, `Anzahl` / `Wert` toggle, soft-keyboard suppression (`showSoftInputOnFocus={false}`), and a `↓` next-denomination key.
- **Admin PIN Numeric Keypads**: Added a full-width numeric `PosKeypad` (`0–9`, `⌫`, `C`, `✓` submit) with `showSoftInputOnFocus={false}` to `src/features/pos/AdminStatusAction.js` and `src/features/customerDisplay/CustomerDisplayExitPrompt.js`.
- **2-Decimal Floating-Comma (`centShift`) Entry**: Added integer-cent `centShift` mode to `src/ui/PriceEditor.js` (digits shift from the right across 2 fixed decimal places, `00` shifts by two places, `⌫` shifts right, manual `,` key hidden) and enabled it in `src/features/pos/CashCheckoutDialog.js` and `src/features/pos/SmoothTotalDialog.js`.
- **Unit Tests**: Added keypad and floating-comma test coverage in `src/features/pos/__tests__/CashCountDialog.test.js`, `src/features/pos/__tests__/AdminStatusAction.test.js`, `src/features/pos/__tests__/CashCheckoutDialog.test.js`, and `src/features/pos/__tests__/ReceiptSmoothAndCashDisplay.test.js`.

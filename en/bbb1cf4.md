# QuixPOS Changelog — `bbb1cf4`

- **Commit:** `bbb1cf40cb8bc47497e0c7e496c65bd0fbfa96e5` (`bbb1cf4`)
- **Date:** 2026-12-13

## Summary

Refined the cash checkout dialog (`Bar abschließen`) by excluding the `500 €` banknote from the quick-add Euro denomination bar, rebalancing the landscape dialog to a compact 600 px width with an equal 1:1 keypad-to-summary split, and sizing keypad buttons to the true 4-column width with shadow padding and capped portrait key heights.

## Changes

- **Cash Checkout Euro Banknote Filter**: Added `EURO_CHECKOUT_NOTES` (excluding `500 €`, keeping `200 €` down to `5 €`) in `src/features/pos/euroCashDenominations.js` and wired `src/features/pos/CashCheckoutDialog.js` to use it in the quick-add bar alongside all 8 Euro coins.
- **Rebalanced Dialog & Keypad Sizing**: Updated `src/features/pos/cashCheckoutLayout.js` and `src/ui/PosKeypad.js` to reduce `CASH_DIALOG_MAX_WIDTH_LANDSCAPE` (`720` → `600`), switch landscape column flex from `5:3` to `1:1`, compute key widths against `POS_KEYPAD_COLS` (4 columns) after subtracting `KEYPAD_SHADOW_PAD`, include shadow padding in `keypadHeight`, and cap portrait key heights (`68` / `64` small).
- **Unit Tests**: Updated `src/features/pos/__tests__/CashCheckoutDialog.test.js` and `src/features/pos/cashCheckoutLayout.test.js` for the updated banknote list, 1:1 landscape split, and keypad dimensions.

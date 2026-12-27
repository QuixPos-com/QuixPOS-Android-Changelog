# QuixPOS Changelog — `de4fe18`

- **Commit:** `de4fe18c5b3930433af64a2ce469966a18c37b35` (`de4fe18`)
- **Date:** 2026-12-27

## Short Summary

Vertically centered fogged dialogs with nav-bar clearance, aligned cash checkout keypad rows, and made Total due reset Cash given

## Summary

Updated fogged dialogs to use symmetric vertical padding (`max(24 dp, bottomInset + 4 dp)`) so dialogs stay vertically centered while clearing the Android system navigation bar instead of double-padding the bottom. In the cash checkout dialog, matched landscape keypad row heights to the adjacent amount/complete rows (`56 dp` standard / `84 dp` large) with flush alignment so the Euro notes and coins fit without scrolling on compact-height tablets (such as the Samsung Tab A11). When Cash given differs from Total due, the Total due card now acts as an elevated reset button that restores Cash given to the exact total without causing any layout shift.

# QuixPOS Änderungsprotokoll — `bbb1cf4`

- **Commit:** `bbb1cf40cb8bc47497e0c7e496c65bd0fbfa96e5` (`bbb1cf4`)
- **Datum:** 2026-12-13

## Zusammenfassung

Der Barzahlungsdialog (`Bar abschließen`) wurde verfeinert: Der `500 €`-Schein wurde aus der Euro-Schnellauswahlleiste entfernt, die Dialogbreite im Querformat auf kompakte 600 px mit einer ausgewogenen 1:1-Aufteilung zwischen Ziffernblock und Zusammenfassung angepasst und die Tasten des Ziffernblocks auf die exakte 4-Spalten-Breite inkl. Schatten-Padding und gedeckelter Tastenhöhe im Hochformat bemessen.

## Änderungen

- **Euro-Scheinfilter im Barzahlungsdialog**: `EURO_CHECKOUT_NOTES` (ohne `500 €`, von `200 €` bis `5 €`) wurde in `src/features/pos/euroCashDenominations.js` hinzugefügt und in `src/features/pos/CashCheckoutDialog.js` zusammen mit allen 8 Euro-Münzen in der Schnellauswahlleiste eingebunden.
- **Ausgewogenere Dialog- & Ziffernblock-Größen**: `src/features/pos/cashCheckoutLayout.js` und `src/ui/PosKeypad.js` wurden angepasst, um `CASH_DIALOG_MAX_WIDTH_LANDSCAPE` (`720` → `600`) zu verringern, das Spaltenverhältnis im Querformat von `5:3` auf `1:1` umzustellen, die Tastenbreiten anhand von `POS_KEYPAD_COLS` (4 Spalten) nach Abzug von `KEYPAD_SHADOW_PAD` zu berechnen, das Schatten-Padding in `keypadHeight` einzubeziehen und die Tastenhöhen im Hochformat zu begrenzen (`68` / `64` klein).
- **Unit-Tests**: `src/features/pos/__tests__/CashCheckoutDialog.test.js` und `src/features/pos/cashCheckoutLayout.test.js` wurden für die angepasste Banknotenliste, die 1:1-Querformat-Aufteilung und die Ziffernblock-Abmessungen aktualisiert.

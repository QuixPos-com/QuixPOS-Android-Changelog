# QuixPOS Änderungsprotokoll — `34ce0bd`

- **Commit:** `34ce0bd9ac7ee7efcccfb2a106a8555934dd832a` (`34ce0bd`)
- **Datum:** 2026-12-12

## Zusammenfassung

Virtuelle Ziffernblöcke wurden im Dialog zur Kassenbestandsbestätigung (`Kassenbestand bestätigen`) sowie in Admin-PIN-Abfragen (Admin-Entsperrung in der App-Leiste und Entsperrung des passiven Kundendisplays) hinzugefügt, und die Zahleneingabe für `Summe glätten` sowie `Bar abschließen` (`Gegeben`) wurde auf den 2-stelligen Fließkomma-Modus (Cent-Shift) umgestellt.

## Änderungen

- **Gemeinsamer Ziffernblock (`PosKeypad`)**: `src/ui/PosKeypad.js` wurde um die optionalen Props `fillWidth`, `showDecimal`, `showDoubleZero`, `onSubmit` / `submitLabel`, `disabled` und individuelle `testID`-Props je Taste erweitert, ohne bestehende Layouts zu verändern.
- **Ziffernblock für die Kassenbestandsbestätigung**: `src/features/pos/CashCountDialog.js` erhielt ein Touch-Ziffernblock-Panel (auf breiten Bildschirmen neben dem zweispaltigen `Scheine` | `Münzen`-Raster, auf schmaleren Bildschirmen darunter) mit Hervorhebung des aktiven Felds, `Anzahl` / `Wert`-Umschaltung, Unterdrückung der Bildschirmtastatur (`showSoftInputOnFocus={false}`) und einer `↓`-Taste für die nächste Stückelung.
- **Admin-PIN-Ziffernblöcke**: Ein vollbreites numerisches `PosKeypad` (`0–9`, `⌫`, `C`, `✓` Bestätigen) mit `showSoftInputOnFocus={false}` wurde in `src/features/pos/AdminStatusAction.js` und `src/features/customerDisplay/CustomerDisplayExitPrompt.js` ergänzt.
- **2-stellige Fließkomma-Eingabe (`centShift`)**: Ein Ganzzahl-Cent-`centShift`-Modus wurde in `src/ui/PriceEditor.js` hinzugefügt (Ziffern rücken von rechts über 2 feste Nachkommastellen ein, `00` verschiebt um zwei Stellen, `⌫` verschiebt nach rechts, manuelle `,`-Taste ausgeblendet) und in `src/features/pos/CashCheckoutDialog.js` sowie `src/features/pos/SmoothTotalDialog.js` aktiviert.
- **Unit-Tests**: Testabdeckung für Ziffernblock und Fließkomma-Eingabe wurde in `src/features/pos/__tests__/CashCountDialog.test.js`, `src/features/pos/__tests__/AdminStatusAction.test.js`, `src/features/pos/__tests__/CashCheckoutDialog.test.js` und `src/features/pos/__tests__/ReceiptSmoothAndCashDisplay.test.js` hinzugefügt.

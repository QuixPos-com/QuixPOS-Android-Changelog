# QuixPOS Änderungsprotokoll — `bca9e0c`

- **Commit:** `bca9e0cfbca9853bbc9f5a47092d0da1effc704f` (`bca9e0c`)
- **Datum:** 2027-01-01

## Kurzzusammenfassung

Interne Positionsnotiz („Notiz - nicht auf dem Beleg“) in den Dialogen zum Hinzufügen und Bearbeiten von Positionen ergänzt

## Zusammenfassung

- **Interne Positionsnotiz:** Unterhalb von **Name auf dem Beleg** gibt es in den Vollbild-Dialogen **Position hinzufügen** (`CustomLineItemDialog`) und **Position bearbeiten** (`ReceiptLineEditDialog`) nun das Feld **Notiz - nicht auf dem Beleg** (`Note - not on receipt`) — im Hoch- wie im Querformat.
- **Sync ohne Beleg- oder Kopfnotiz-Leak:** Die getrimmte Notiz wird pro Position gespeichert und beim Sync als `orderItems[].note` (`POST /api/v1/order`) übertragen. `resolveReceiptNote()` in `receiptRepository.js` übernimmt `line.note` nun ausschließlich für `tse-custom-signature`-Zeilen, sodass normale Positionsnotizen nicht in die Auftrags-Kopfnotiz wandern. Der Belegdruck bleibt unverändert.
- **Screenshots:** Alle 14 dunklen und hellen Playwright-Baselines für `dialog-custom-line` und `dialog-receipt-line-edit` wurden neu erzeugt.

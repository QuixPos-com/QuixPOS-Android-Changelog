# QuixPOS Änderungsprotokoll — `f58dabd`

- **Commit:** `f58dabd8ba2cb1badca57dad809a6675a837f83d` (`f58dabd`)
- **Datum:** 2026-12-18

## Kurzzusammenfassung

SumUp-Abbruch per 10-Sekunden-Halten hinzugefügt

## Zusammenfassung

Auf dem SumUp-Zahlungsbutton wurde ein 10-Sekunden-**Hard-Cancel** per langem Gedrückthalten (`Halten zum Abbrechen…` / `Hold to cancel…`) hinzugefügt, damit Kassenkräfte einen hängenden Kartenzahlungsvorgang sofort abbrechen können, ohne auf ein nicht erreichbares Lesegerät warten zu müssen – bei bereits bezahlten Belegen wird der Abbruch verweigert.

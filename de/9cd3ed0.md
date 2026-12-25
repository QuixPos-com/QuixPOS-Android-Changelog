# QuixPOS Änderungsprotokoll — `9cd3ed0`

- **Commit:** `9cd3ed0fe89e795d10f48b5a35f13931e9b523c3` (`9cd3ed0`)
- **Datum:** 2026-12-25

## Kurzzusammenfassung

Mehrbild-Überblendung für Kacheln hinzugefügt

## Zusammenfassung

Mehrbild-Synchronisierung und sanfte Überblendungen für Kategorie- und Artikelkacheln im Katalog wurden hinzugefügt. Mehrere Bilder pro Eintrag werden nach Seitenverhältnis gruppiert, sodass unpassende Formate übersprungen werden, über ein nahtloses Datenbank-Upgrade lokal zwischengespeichert und mit zufälligen Wechselzeiten flackerfrei und natürlich versetzt zwischen benachbarten Kacheln übergeblendet.

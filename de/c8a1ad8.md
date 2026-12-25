# QuixPOS Änderungsprotokoll — `c8a1ad8`

- **Commit:** `c8a1ad89367236585dbeb7db4fe3b5e5b30c63e5` (`c8a1ad8`)
- **Datum:** 2026-12-18

## Kurzzusammenfassung

Kassentöne auf Gerätelautsprecher umgeleitet

## Zusammenfassung

POS- und Barcode-Signaltöne werden auf Android nun direkt über den integrierten Gerätelautsprecher ausgegeben, ohne Audio-Fokus anzufordern – sodass Kassensignale am Tablet hörbar bleiben, während Hintergrundmusik über Bluetooth-Lautsprecher läuft; zudem wurde die Abfrage der lokalen Netzwerkberechtigung für Android 17 beim App-Start ergänzt.

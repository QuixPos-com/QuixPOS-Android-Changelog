# QuixPOS Änderungsprotokoll — `fad4bd8`

- **Commit:** `fad4bd82b06ffe9326e6feffd72e5a9123d88869` (`fad4bd8`)
- **Datum:** 2026-12-25

## Kurzzusammenfassung

Optionalen internen Android-Sync-Server hinzugefügt

## Zusammenfassung

Ein optionaler integrierter QuixPOS-Server für Android (`arm64-v8a` und `x86_64`) wurde hinzugefügt und lässt sich in den Synchronisations-Einstellungen aktivieren (standardmäßig deaktiviert). Im aktiven Zustand ruft die Kassen-Synchronisation die `/api/v1`-Endpunkte und Live-Events ohne Authentifizierung oder Netzwerk-Sockets direkt im Prozess per JNI auf, und ein automatischer QuixPOS Mgmt-Lesezeichen-Tab (`/`) öffnet sich über Loopback bereits angemeldet. Zusätzlich bieten die Synchronisations-Einstellungen einen Schalter für den vollständigen Netzwerk-Modus, einen konfigurierbaren HTTP-Port sowie eine Live-Statuskarte mit lokalen/LAN-URLs, VFS-Größe und Dateianzahl, Datenbank- und Speicherbelegung sowie Aktionen zum Aktualisieren und Neustarten; die eingebettete SQLite-Engine und das Datenverzeichnis bleiben dabei vollständig von der POS-Datenbank isoliert.

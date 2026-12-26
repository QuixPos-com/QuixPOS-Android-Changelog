# QuixPOS Änderungsprotokoll — `fce35e2`

- **Commit:** `fce35e281b3c5f3040565189a2eeea4f6ede566a` (`fce35e2`)
- **Datum:** 2026-12-26

## Kurzzusammenfassung

HTTP-403-Fehler beim Auftrags-Sync an den internen Server behoben, Mandant-ID entfernt und Backend-Build-Version angezeigt

## Zusammenfassung

Bei `embedded://`-Sync-Aufrufen (`submitOrder`, `fetchOrders`, `fetchCustomers` sowie Kundendisplay-Endpunkten) wird `mandantId` nicht mehr mitgesendet, sodass der eingebettete Server automatisch das aktive lokale Unternehmen verwendet, statt Aufträge bei veralteter oder abweichender `mandantId` mit HTTP 403 abzulehnen; zudem werden kleingeschriebene `error`-Fehlermeldungen des Backends ausgewertet. Im Sync-Status-Dialog wurde die Zeile „Mandant-ID“ entfernt und die JTL-POS-Protokollversion (`1.10.12.0`) durch die vom Backend über `/api/v1/init` gelieferte Build-Version ersetzt.

# QuixPOS Änderungsprotokoll — `d8c0bd2`

- **Commit:** `d8c0bd262a33a510bed9a1a42ca1cc3a78085897` (`d8c0bd2`)
- **Datum:** 2026-12-29

## Kurzzusammenfassung

Ersteinrichtungs-Dialog mit internem Server, Admin-Einladungs-PIN und Demo-TSE-Schalter ergänzt

## Zusammenfassung

Ein Ersteinrichtungs-Dialog wurde für Neuinstallationen hinzugefügt. Auf Android startet der Schalter für den internen Server den integrierten QuixPOS-Server inklusive Netzwerk-Modus (`0.0.0.0`) und mDNS-Erkennung (`quixposserver.local`), legt die eingegebene Firma direkt im eingebetteten Rust-Backend an und erzeugt eine einmalige 6-stellige Admin-Einladungs-PIN. Diese wird gemeinsam mit den Netzwerk-Adressen des Servers (inkl. Kopieren-Schaltflächen) angezeigt, sodass ein Admin-Konto bequem im Browser über „Mit PIN registrieren“ eingerichtet werden kann. Zusätzlich wurde für Android und Web ein Demo-TSE-Schalter ergänzt, der die Sandbox-Cloud-TSE (`tse.quixpos.com:20001`) automatisch mit einer erzeugten Demo-Seriennummer konfiguriert und koppelt.

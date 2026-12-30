# QuixPOS Änderungsprotokoll — `d8c0bd2`

- **Commit:** `d8c0bd262a33a510bed9a1a42ca1cc3a78085897` (`d8c0bd2`)
- **Datum:** 2026-12-30

## Kurzzusammenfassung

Ersteinrichtungs-Dialog (interner Server, Admin-Einladungs-PIN, Demo-TSE) ergänzt sowie eingebetteten Server um FinTS-3.0-Banking, OpenRouter-Guthabenwarnung, verbesserte KI-Bildanalyse/-Optimierung und Performance-Upgrades erweitert

## Zusammenfassung

Ein Ersteinrichtungs-Dialog wurde für Neuinstallationen hinzugefügt. Auf Android startet der Schalter für den internen Server den integrierten QuixPOS-Server inklusive Netzwerk-Modus (`0.0.0.0`) und mDNS-Erkennung (`quixposserver.local`), legt die eingegebene Firma direkt im eingebetteten Backend an und erzeugt eine einmalige 6-stellige Admin-Einladungs-PIN. Diese wird gemeinsam mit den Netzwerk-Adressen des Servers (inkl. Kopieren-Schaltflächen) angezeigt, sodass ein Admin-Konto bequem im Browser über „Mit PIN registrieren“ eingerichtet werden kann. Zusätzlich wurde für Android und Web ein Demo-TSE-Schalter ergänzt, der die Sandbox-Cloud-TSE (`tse.quixpos.com:20001`) automatisch mit einer erzeugten Demo-Seriennummer konfiguriert und koppelt.

Darüber hinaus wurden der eingebettete QuixPOS-Server und QuixPOS Mgmt umfassend aktualisiert: FinTS-3.0-Bankkonten und Banking-Einstellungen, Verwaltung von Einladungs-PINs sowie PIN-Registrierung im Login, OpenRouter-Guthabenanzeige in den Einstellungen mit Warnung im KI-Chat unter 1 $, vollständige Kostenerfassung für kostenpflichtige Tools, Vision, Serper-Suche und Sprachtranskription, aktualisierte KI-Voreinstellungen (Standard-LLM `tencent/hy4.1-flash`, konfigurierbares Vision-Modell standardmäßig `gemma-4-31b-it` mit 1536 px), Schachbrett-Transparenzdarstellung und erweiterte Bildoptimierungs-Tools, breiterer Chat-Drawer, verbesserte Telegram-Bot-Statusmeldungen und Medienvorschau, alphanumerische Sortierung von Varianten-Unterartikeln in Artikelkacheln, Speichern-Symbole nur bei ungespeicherten Einstellungsänderungen sowie neue Datenbankindizes für schnellere Abfragen.

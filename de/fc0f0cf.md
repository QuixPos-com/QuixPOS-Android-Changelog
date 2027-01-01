# QuixPOS Änderungsprotokoll — `fc0f0cf`

- **Commit:** `fc0f0cfd0d231f24d3ef415d1844341910daa0fd` (`fc0f0cf`)
- **Datum:** 2027-01-01

## Kurzzusammenfassung

Eingebetteten QuixPOS-Server & Mgmt um FinTS-3.0-Sync/TAN-Umsätze, Auftrag-Konten-Verwaltung, Webshop-Auftragserweiterungen, integrierte QuixPOS-Wissensdatenbank für die KI und GPT-6-Luna-Standard-LLM aktualisiert

## Zusammenfassung

Der eingebettete QuixPOS-Server (`quixposserver-v0.1.0.aar`, `dashrust 8e003c5` / `c0958b9` + `dashfront b600a40`) sowie das eingebettete `/POS/*`-Web-Bundle (`fc0f0cf`) wurden aktualisiert:

- **FinTS-3.0-Banking-Sync (Schema v45):** Vollständige FinTS-3.0-Synchronisation mit Bankkonten-Erkennung, TAN-Freigabe und Anzeige synchronisierter Kontoumsätze in QuixPOS Mgmt ergänzt.
- **Zahlungen & Auftrag-Konten:** Neue Verwaltungsseite **Auftrag Konten** unter **Zahlungen** mit Bearbeiten, Zusammenführen und Zahlungsstatistiken sowie Warnung und doppelter Bestätigung beim rekursiven Löschen von Vaterartikeln mit Varianten-Kindern.
- **Webshop-Auftragssync (`POST /v1/order`):** Erweiterte Auftrags-Metadaten, Versandfähigkeits-Status, Adress-Upsert sowie PDF-/XML-Anhänge hinzugefügt.
- **KI-Assistent, Wissensdatenbank & Bilder:** Standard-LLM-Voreinstellung von `tencent/hy4.1-flash` auf `openai/gpt-6-luna` umgestellt, virtuelle QuixPOS-Wissensdatenbank (`skills/quixpos-kb/`, 405 Screenshots) samt verbesserter Subagent-Planung und Tool-Kostenhinweisen integriert, automatisches Zuschneiden transparenter und einfarbiger Ränder bei heruntergeladenen Bildern ergänzt, dunkle Vorschaubalken in Chat-Markdown-Bildern behoben und Inline-Markdown-Bilder aus Telegram-Antworten entfernt.

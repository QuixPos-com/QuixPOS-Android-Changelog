# QuixPOS Änderungsprotokoll — `de4fe18`

- **Commit:** `de4fe18c5b3930433af64a2ce469966a18c37b35` (`de4fe18`)
- **Datum:** 2026-12-27

## Kurzzusammenfassung

Dialoge vertikal zentriert, Ziffernblock-Reihen im Bar-Kassieren angeglichen und „Fälliger Betrag“ als Zurücksetzen-Schaltfläche ergänzt

## Zusammenfassung

Überlagerte Dialoge verwenden nun symmetrische vertikale Außenabstände (`max(24 dp, bottomInset + 4 dp)`), sodass sie vertikal zentriert bleiben und die Android-Navigationsleiste sauber freihalten, statt den unteren Rand doppelt einzurücken. Im Dialog „Kassieren Bar“ wurden die Zeilenhöhen des Ziffernblocks im Querformat an die danebenliegenden Betrags- und Abschlusszeilen angeglichen (`56 dp` Standard / `84 dp` Groß), sodass alle Euro-Scheine und -Münzen auch auf kompakteren Tablets (wie dem Samsung Tab A11) ohne Scrollen sichtbar bleiben. Weicht „Gegeben“ von „Fälliger Betrag“ ab, wird „Fälliger Betrag“ nun ohne Layout-Verschiebung zu einer Schaltfläche, mit der „Gegeben“ direkt auf den fälligen Betrag zurückgesetzt werden kann.

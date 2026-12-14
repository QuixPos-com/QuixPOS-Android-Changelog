# QuixPOS Änderungsprotokoll — `bf3c43d`

- **Commit:** `bf3c43d9c6cd8403cdd6fdb57d9f5ef4eb0c12e0` (`bf3c43d`)
- **Datum:** 2026-12-13

## Zusammenfassung

Das flache dunkle Katalog-Nebel-Overlay wurde durch einen Milchglas-Weichzeichner-Hintergrund über der Katalogspalte (`CatalogStage` / `CatalogFogLayer`) ersetzt, die doppelte Einfärbung des Android-Dialog-Blurs wurde behoben, sodass die Abdunklung auf Android der Web-Ansicht entspricht, und veraltete Android-3-Tasten-Navigationsleisten-Scrim-Farben nach Theme-Wechseln zur Laufzeit wurden korrigiert.

## Änderungen

- **Milchglas-Hintergrund über dem Katalog**: `src/features/pos/CatalogStage.js` und `src/features/pos/CatalogFogLayer.js` wurden aktualisiert, um die Katalogspalte in ein bereichsbezogenes `DialogBlurTarget` (`catalogBlurTargetRef`) einzuschließen und `DialogBlurBackdrop` nur dann einzuhängen, wenn `fog` aktiv ist, sodass im normalen Verkaufsbetrieb keinerlei Blur-Aufwand entsteht.
- **Bereichsbezogene Blur-Ziele & Single-Pass-Android-Tint**: `DialogBlurTarget` und `DialogBlurBackdrop` in `src/ui/DialogBlur.js` und `src/ui/DialogBlur.web.js` akzeptieren nun explizit `targetRef` / `blurTarget`; das gemeinsame `getDialogFogColors(dark)` wurde nach `src/ui/DialogBlurContext.js` extrahiert (wiederverwendet von `src/ui/PosDialog.js`), und das Android-Blur-Tinting übergibt jetzt `androidColor="transparent"` mit einem einzelnen Overlay-`View`, sodass `@danielsaraldi/react-native-blur-view` die Tönung nicht mehr doppelt anwendet.
- **Sofortige Android-Navigationsleisten-Theme-Updates**: `setNavigationBarColor` in `android/app/src/main/java/com/pos420/SystemBarColorModule.kt` deaktiviert nun `window.isNavigationBarContrastEnforced` ab Android 10 und ruft `decorView.requestApplyInsets()` sowie `decorView.invalidate()` auf, wodurch veraltete System-Scrims über der 3-Tasten-Leiste nach einem Theme-Wechsel zur Laufzeit entfallen.
- **Unit-Tests**: `src/features/pos/CatalogStage.test.js` wurde hinzugefügt und `src/ui/PosDialog.test.js` aktualisiert, um das bereichsbezogene Katalog-Milchglas-Mounting und das Single-Pass-Android-Tint-Rendering zu prüfen.

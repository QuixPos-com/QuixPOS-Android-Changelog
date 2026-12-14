# QuixPOS Changelog — `bf3c43d`

- **Commit:** `bf3c43d9c6cd8403cdd6fdb57d9f5ef4eb0c12e0` (`bf3c43d`)
- **Date:** 2026-12-13

## Summary

Replaced the flat dark catalog fog overlay with a frosted-glass blur backdrop over the catalog column (`CatalogStage` / `CatalogFogLayer`), fixed Android dialog blur double-tinting so Android backdrop darkness matches web, and fixed stale Android 3-button navigation bar scrim colors after runtime theme switches.

## Changes

- **Frosted Catalog Fog Backdrop**: Updated `src/features/pos/CatalogStage.js` and `src/features/pos/CatalogFogLayer.js` to wrap the catalog column in a scoped `DialogBlurTarget` (`catalogBlurTargetRef`) and mount `DialogBlurBackdrop` only while `fog` is active so normal selling incurs zero blur cost.
- **Scoped Blur Targets & Single-Pass Android Tint**: Extended `DialogBlurTarget` and `DialogBlurBackdrop` in `src/ui/DialogBlur.js` and `src/ui/DialogBlur.web.js` to accept an explicit `targetRef` / `blurTarget`, extracted shared `getDialogFogColors(dark)` into `src/ui/DialogBlurContext.js` (reused by `src/ui/PosDialog.js`), and changed Android blur tinting to pass `androidColor="transparent"` with a single-pass overlay `View` so `@danielsaraldi/react-native-blur-view` no longer composites the tint twice.
- **Immediate Android Navigation Bar Theme Updates**: Updated `setNavigationBarColor` in `android/app/src/main/java/com/pos420/SystemBarColorModule.kt` to disable `window.isNavigationBarContrastEnforced` on Android 10+ and call `decorView.requestApplyInsets()` and `decorView.invalidate()`, eliminating the stale system scrim over the 3-button bar after switching themes at runtime.
- **Unit Tests**: Added `src/features/pos/CatalogStage.test.js` and updated `src/ui/PosDialog.test.js` to verify scoped catalog frosted blur mounting and single-pass Android tint rendering.

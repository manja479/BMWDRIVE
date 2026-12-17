# BMWDrive v0.3

An iOS-first, CarPlay-inspired website/PWA for the 2011 BMW 328i E90.

## v0.3
- First-launch device setup for iPod touch 7, iPad mini 6, or iPhone 16e.
- Saves the selected display profile on the device; change it later in Settings.
- Device-specific layout rules, including a compact iPod profile and expanded iPad layout.
- Car-style home launcher, persistent navigation rail, and dedicated music screen.
- Local audio selection, playlist, playback controls, shuffle, repeat, and seek.
- Apple Maps shortcut and demo-only vehicle display.
- iOS 15-friendly viewport-height fallback and refreshed service-worker cache version.

## Important limitations
- This is a CarPlay-inspired PWA, not Apple's certified CarPlay interface or a native CarPlay app.
- Music playback is for audio files selected by the user. Apple Music's protected streaming catalog is not exposed to this standalone website.
- The Phone tile is a placeholder; a website cannot take over iOS system calling.
- Vehicle readings are demonstration-only. No live OBD connection is active.
- iOS Safari does not support Web Bluetooth. A BLE OBD adapter needs a supported native bridge or gateway.
- Shift lights are display-only; they do not control the DME rev limiter or transmission.

## Deploy
GitHub Pages: Repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.

Expected URL: https://manja479.github.io/BMWDRIVE/

Open the HTTPS URL in Safari, tap Share → Add to Home Screen, then launch the Home Screen icon for standalone display. The first launch asks you to select your device profile.

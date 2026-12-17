# BMWDrive v0.2

A lightweight, iOS-first, CarPlay-inspired website for the 2011 BMW 328i E90.

## Version 0.2 focus
- Car-style launcher with large app tiles and persistent navigation rail.
- Dedicated music-player screen with now-playing art panel, track list, seek bar, playback controls, shuffle and repeat.
- Local audio-file selection from iOS Files.
- Maps shortcut to Apple Maps.
- Vehicle dashboard screen with RPM/speed presentation and F1-inspired shift-light strip.
- Responsive portrait/landscape layout, designed for older iOS Safari as well as modern iPhones and iPads.
- No external JavaScript or CSS dependencies.

## Limitations
- This is a CarPlay-inspired PWA, not Apple's certified CarPlay interface and not a native CarPlay app. A website cannot replace the system CarPlay experience.
- The music player currently plays user-selected local audio files. Apple Music's protected streaming catalog is not available to this standalone website.
- Phone tile is a placeholder; websites cannot take over the iPhone's system calling interface.
- Vehicle gauges are demo-only; no live OBD connection is active.
- iOS Safari does not support Web Bluetooth, so a BLE OBD adapter requires a separate supported bridge.
- Shift lights are display-only and do not control the DME rev limiter or transmission.

## GitHub Pages
Repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.

Expected URL: https://manja479.github.io/BMWDRIVE/

Open the HTTPS URL in Safari, tap Share → Add to Home Screen, then launch from the Home Screen for standalone display.
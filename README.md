# BMWDrive v0.9

An iOS-first, CarPlay-inspired website/PWA for the 2011 BMW 328i E90.

## Current build · v0.5
- First-launch device setup for iPod touch 7, iPad mini 6, or iPhone 16e.
- CarPlay Ultra-inspired launcher with colorful layered wallpaper, native-style rounded app icons, status row, and device-adaptive sizing.
- Integrated translucent quick-launch dock inside the home screen for Maps, Music, Phone, and the app launcher; the separate navigation rail is hidden on the home screen and retained in app views.
- Refined launcher and dock icon rendering with crisp inline SVG artwork, layered highlights, rounded icon edges, subtle depth, and reduced-motion support.
- Dedicated Now Playing tile and Apple Music web-player shortcut.
- Saves the selected display profile on the device; change it later in Settings.
- Device-specific layout rules, including a compact iPod profile and expanded iPad layout.
- Landscape-first full-screen cockpit layout for all three profiles, with a five-column/two-row home launcher, adjusted dock and safe compact sizing for short landscape screens.
- Screenshot QA hotfix: force inactive screens to remain hidden, keep the home launcher isolated from the Music screen, and enforce square app-icon dimensions with non-collapsing SVG artwork.
- Added a unified Driving Mode with quick links to Maps, Music, and vehicle gauges, plus an on-device maintenance reminder note. Vehicle readings remain explicitly labeled demo data.
- Single-page navigation: Maps and Phone open inside BMWDrive; the Maps view embeds OpenStreetMap with in-app place search and does not navigate the top-level browser.
- Apple Music button no longer redirects away. It explains the web authorization limitation while keeping local-file playback available in BMWDrive.
- Landscape music layout keeps Now Playing and Up Next side-by-side; portrait remains supported as an alternate layout.
- Car-style home launcher, persistent navigation rail, and dedicated music screen.
- Local audio selection, playlist, playback controls, shuffle, repeat, and seek.
- Apple Maps shortcut and demo-only vehicle display.
- iOS 15-friendly viewport-height fallback and refreshed service-worker cache version.

## Important limitations
- This is a CarPlay-inspired PWA, not Apple's certified CarPlay interface or a native CarPlay app.
- Local audio files play inside BMWDrive. The Apple Music button opens https://music.apple.com/ in Apple's web player; sign in there to use your subscription. Without Apple developer credentials and MusicKit setup, the protected Apple Music catalog cannot be embedded in BMWDrive.
- The Phone tile is a placeholder; a website cannot take over iOS system calling.
- Vehicle readings are demonstration-only. No live OBD connection is active.
- iOS Safari does not support Web Bluetooth. A BLE OBD adapter needs a supported native bridge or gateway.
- Shift lights are display-only; they do not control the DME rev limiter or transmission.

## Deploy
GitHub Pages: Repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.

Expected URL: https://manja479.github.io/BMWDRIVE/

Open the HTTPS URL in Safari, tap Share → Add to Home Screen, then launch the Home Screen icon for standalone display. The first launch asks you to select your device profile. The home screen uses a landscape-first five-column, two-row launcher with device-specific icon sizing, and adapts to portrait layouts when rotated vertically.

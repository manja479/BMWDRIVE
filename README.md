# BMWDrive

Lightweight, dependency-free, iOS-first BMW E90 cockpit prototype.

## Included
- Responsive dashboard designed with an iOS 15-compatible JavaScript baseline.
- RPM and speed gauge presentation with F1-inspired shift-light strip.
- User-adjustable shift threshold and redline warning.
- Local audio-file player using files selected from the device.
- PWA manifest and basic offline shell caching.
- 2011 BMW 328i E90 vehicle profile.

## Important limitations
- Dashboard values are simulated/demo values. No live OBD data is read.
- iOS Safari does not support Web Bluetooth; a BLE adapter cannot connect directly to this page.
- Shift lights are display-only and do not control the DME rev limiter or 6L45 transmission.
- Music playback is for files selected on-device. Apple Music's streaming catalog is not integrated.
- The SVG icon may not be used as a home-screen icon by every iOS version; a PNG icon can be added in a later asset pass.

## Enable GitHub Pages
Open repository **Settings → Pages**. Choose **Deploy from a branch**, select **main** and **/(root)**, then save.

Expected site address: https://manja479.github.io/BMWDRIVE/

When Pages reports deployment complete, open the HTTPS address in Safari → Share → Add to Home Screen. Launch BMWDrive from the Home Screen icon for standalone display.
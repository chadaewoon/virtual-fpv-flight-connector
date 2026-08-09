---
layout: legal
title: Changelog
---

# Changelog

[한국어 변경 기록](https://chadaewoon.github.io/virtual-fpv-flight-connector/CHANGELOG.html)

## [0.48] - 2026-08-08

### Changed

- Replaced the cubic blended angular-rate curve in manual flight mode with the Betaflight Actual Rates model.
- Added independent roll/pitch and yaw center-sensitivity values, expressed directly in deg/s, to both craft presets.
- Preserved the existing maximum rates (cinewhoop 800/400 and 5-inch 1100/500) and adjusted the 5-inch preset expo from 0.65 to 0.5.
- Reworded the rate-curve comment to describe the implementation in terms of published behaviour. The function is an independent JavaScript implementation of a publicly documented curve, not a port of C source.
- Added an on-screen notice that Google website restrictions on an API key do not apply when the single-file local edition is opened via `file://`, in all five interface languages.

### Added

- Added a table to `ASSET_PROVENANCE.md` recording the comparison of all 25 built-in launch-point coordinates against publicly published Wikipedia coordinates, verified on 8 August 2026.

### Documentation

- Applied a consistent layout to every document published on the public site and normalized inter-document links to absolute site URLs so they no longer break on GitHub Pages.

### Verified

- Confirmed that full positive and negative stick inputs preserve the configured maximum rates and that the center slopes match their configured sensitivities.
- Confirmed that throttle handling, flight-physics constants, controller input/deadzone/mapping, Normal mode, and capture-related code were not changed.
- Confirmed that the 25 coordinates in the provenance table match the in-program launch-point list exactly.
- Confirmed that the five language dictionaries hold an identical number of entries and that on-screen attribution settings and Google logo presentation were left unchanged.

## [0.47] - 2026-08-05

### Changed

- Removed Dubai / Burj Khalifa and Singapore / Marina Bay from the built-in launch-site list.
- Added 15 new launch sites across North America, Europe, East Asia, and South America, and standardized the existing Hong Kong entry as Victoria Harbour.
- Added complete Korean, English, Japanese, Simplified Chinese, and Traditional Chinese labels for all built-in launch sites.
- Moved the Cesium, Google Maps, and dynamic data-provider attribution group from the lower-left corner to the lower center without changing its order.
- Added a dark translucent backing and stronger text shadow to improve attribution readability while preserving the official 18 px Google Maps logo and required clear space.

### Verified

- Confirmed that all five language dictionaries contain every launch-site key and no removed Dubai or Singapore key remains.
- Confirmed 25 unique built-in coordinate pairs and preserved New York as the default selection.

## [0.46] - 2026-08-02

### Fixed

- Replaced the v0.44-v0.45 error-object and runtime-state classifier with a final user-display-string check.
- Added two safeguards that block exactly `[Promise] Request has failed.` both in the Promise handler and immediately before writing to the user error box.
- Preserved user-visible reporting when that message contains additional detail and for every other error.
- Left the footer legal-document link structure unchanged in this release.

### Verified

- Confirmed suppression for generic error objects, strings, and whitespace variants of the exact message.
- Confirmed that Promise errors with HTTP or other detail and ordinary errors remain visible.

## [0.45] - 2026-08-02

### Fixed

- Fixed the v0.44 classifier missing the status-less `Request has failed.` rejection when it was delivered as a generic error object after a successful flight.
- Removed reliance on a specific Cesium error class. The rejection is downgraded to a developer-console warning only when a flight has entered successfully, the tileset exists, the message matches exactly, and no HTTP status code is present.
- Preserved user-visible reporting for API-key, tileset-creation, required-resource, and all other Promise failures.
- Left the footer legal-document link structure unchanged in this release.

## [0.44] - 2026-08-02

### Fixed

- Fixed a `file://`-only case where a non-fatal Cesium auxiliary request failure without an HTTP status code was presented by the global Promise handler as a red fatal error.
- Downgraded only the exact Cesium `RequestErrorEvent` (`Request has failed.`, no status code) occurring after the tileset has already been created to a developer-console warning.
- Preserved user-visible error reporting for API-key failures, tileset creation failures, resource-loading failures, and all other code or Promise errors.

## [0.43] - 2026-08-02

### Fixed

- Fixed a release-blocking startup failure in which CSP prevented the CesiumJS 1.142 release build from using the JavaScript `Function` constructor.
- Added the CesiumJS-required `'unsafe-eval'` allowance to `script-src` in both web and downloadable editions while retaining `'wasm-unsafe-eval'` for WebAssembly.
- Distinguished a missing Cesium script from a loaded-but-uninitialized engine and added diagnostic messages in all five UI languages.

### Security and documentation

- Kept executable script sources self-hosted and added only the CSP compatibility allowance required by CesiumJS.
- Documented the security trade-off and scope of `'unsafe-eval'` in both security-policy documents.
- Updated release filenames, supported-version statements, publishing instructions, and current-document version labels to v0.43.

## [0.42] - 2026-08-02

### Fixed

- Corrected path-scoped host sources in the downloadable edition's Content Security Policy so GitHub Pages subresources are allowed under CSP path-matching rules.
- Updated the Google Photorealistic 3D Tiles call to the current two-options-object API.

### Security, privacy, and compliance

- Updated the self-hosted runtime from CesiumJS 1.120 to 1.142.0 and retained the official Apache 2.0 and third-party notice files.
- Replaced the Cesium-hosted legacy `Google` image request with Google's unmodified official `Google Maps` attribution asset, self-hosted in the repository.
- Kept dynamic tile data-provider attributions visible through `showCreditsOnScreen = true`.
- Masked the API-key field by default and added a user-controlled reveal/hide button.
- Added a plain-language EEA limitation notice and links to Google's current EEA information.
- Defined the Project Operator consistently as Cha Daewoon (@chadaewoon).
- Described self-hosting as reducing, rather than eliminating, supply-chain risk.

### Accessibility and documentation

- Added dialog semantics, focus restoration, keyboard focus containment, and accessible API-key controls.
- Added complete English counterparts for the public documentation set.
- Clarified that Google Maps supplies the map background and dynamic map attribution, while the project supplies the virtual aircraft, flight physics, controls, and HUD.

## [0.41] - 2026-08-02

- Self-hosted CesiumJS 1.120 and IBM Plex Mono, removing executable third-party CDN dependencies and reducing supply-chain risk.
- Added a Content Security Policy and `strict-origin-when-cross-origin` referrer policy.
- Added embedded legal summaries to the downloadable edition and the web start screen.
- Added original CesiumJS and IBM Plex Mono license/notice files.
- Renamed the product to VIRTUAL FPV FLIGHT CONNECTOR.
- Added API-key deletion and local-storage risk notices.
- Preserved on-screen credits, user-provided keys, numeric latitude/longitude launch points, and five-language UI.

## [0.40] - 2026-08-02

- Removed external POI/place-description lookup and natural-language search.
- Allowed only numeric latitude/longitude input for additional launch points.
- Removed map capture, recording, and export features from the public structure.
- Strengthened non-affiliation and attribution notices.

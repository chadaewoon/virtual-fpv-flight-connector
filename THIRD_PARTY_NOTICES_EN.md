---
layout: legal
title: Third-Party Notices (English)
permalink: /THIRD_PARTY_NOTICES_EN.html
---

# Third-Party Components and Notices

Applicable release: VIRTUAL FPV FLIGHT CONNECTOR v0.48 public release  
Last reviewed: August 2, 2026

The project MIT License applies only to project-authored code. The following services, content, components, and trademarks remain subject to their owners' terms and licenses.

## 1. Google Maps Platform and Photorealistic 3D Tiles

The application uses a user-provided Google Maps Platform API key to display Google Photorealistic 3D Tiles in real time.

- Provider: Google LLC and relevant data providers
- [Google Maps Platform Terms of Service](https://cloud.google.com/maps-platform/terms)
- [Google Maps Platform EEA Terms of Service](https://cloud.google.com/terms/maps-platform/eea)
- [Google Maps Platform EEA Service Specific Terms](https://cloud.google.com/terms/maps-platform/eea/maps-service-terms/)
- [Google Maps End User Additional Terms](https://maps.google.com/help/terms_maps/)
- [Google Privacy Policy](https://policies.google.com/privacy)
- [Map Tiles API Policies](https://developers.google.com/maps/documentation/tile/policies)

Google Maps content and marks are not licensed under this repository's MIT License. Google Maps supplies the 3D map background and dynamic data attributions; the project supplies the virtual aircraft, flight physics, controls, and HUD. On-screen Google Maps and data-provider attributions must not be removed, altered, hidden, blocked, or obscured.

Photorealistic 3D Tiles may be unavailable to projects linked to an EEA billing account. See Google's [EEA Map Tiles information](https://developers.google.com/maps/comms/eea/map-tiles).

The project is not affiliated with, endorsed by, sponsored by, or certified by Google.

## 2. CesiumJS

- Component: CesiumJS 1.142 (`cesium@1.142.0`, `Build/Cesium` release build)
- Distribution: self-hosted under `lib/cesium/1.142/`
- Copyright: CesiumGS, Inc. and CesiumJS contributors
- License: Apache License 2.0
- Project: [CesiumJS](https://github.com/CesiumGS/cesium)

The runtime files are copied without source modification from the official npm release. Required copyright, patent, license, and third-party notices are retained in:

- `lib/cesium/1.142/LICENSE.md`
- `lib/cesium/1.142/ThirdParty.json`

Included runtime material consists of `Cesium.js`, `Assets/`, `Widgets/`, `Workers/`, and `ThirdParty/`. Unused ESM/CJS entry points and the unminified build are excluded. CesiumJS contains components under Apache-2.0, MIT, BSD, SIL OFL, and other licenses; the bundled notice files contain the authoritative list.

Apache License 2.0 does not grant trademark rights in “Cesium” or “CesiumJS.” Those names are used only to identify the component. The project is not affiliated with or certified by Cesium.

### Google Maps attribution logo

Google's current Map Tiles API policy directs new implementations to use `Google Maps` attribution. The project includes the following unmodified official asset supplied by Google:

- File: `assets/google-maps-attribution/GoogleMaps_Logo_WithDarkOutline_2x.png`
- Official source: [Google Maps attribution assets](https://developers.google.com/maps/documentation/tile/policies#display_google_maps_attribution)
- Display: outlined logo for a busy map background, 18 px high, with required clear space and `Google Maps` accessible alternative text

The logo and Google marks are not covered by the repository's MIT License and are used only to provide the attribution required for Google Maps Platform content. CesiumJS library files are not modified; at runtime the default logo-credit factory is configured to reference the current official asset. Dynamic data-provider text supplied in tile responses remains unaltered and visible through `showCreditsOnScreen = true`.

### Downloadable edition

The single-file downloadable edition obtains CesiumJS from:

```text
https://chadaewoon.github.io/virtual-fpv-flight-connector/lib/cesium/1.142/
```

It requires network access and may stop working if the official Pages site is renamed, moved, deleted, or disabled.

## 3. IBM Plex Mono

- Font: IBM Plex Mono, Latin and Latin Extended subsets, weights 400, 500, and 600
- Source package: `@fontsource/ibm-plex-mono` 5.3.0
- Distribution: self-hosted under `lib/fonts/ibm-plex-mono/`
- License: SIL Open Font License 1.1

The font files are unmodified. The copyright and full license text are retained in `lib/fonts/ibm-plex-mono/OFL.txt`. The font is not sold separately and Reserved Font Names are not changed. CJK characters use the user's operating-system fonts.

## 4. GitHub Pages

The web edition may be hosted through GitHub Pages. GitHub services and marks are governed by GitHub's own terms and privacy statement.

- [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)

## 5. Start-screen background and icon

According to the project provenance record, the orbital-Earth start-screen image was generated for this project with ChatGPT and is embedded as a Base64 JPEG. The Earth-and-quadcopter SVG icon is project-specific artwork embedded in the HTML. See [ASSET_PROVENANCE_EN.md](https://chadaewoon.github.io/virtual-fpv-flight-connector/ASSET_PROVENANCE_EN.html).

## 6. Data sources not included

The v0.48 public release does not call or include Wikipedia, Wikimedia, OpenStreetMap, Nominatim, or Overpass location descriptions or databases.

## 7. Reporting notice errors

Report missing or inaccurate license and copyright notices through a GitHub Issue. Do not include credentials or sensitive security information in a public Issue.

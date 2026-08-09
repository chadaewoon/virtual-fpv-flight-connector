---
layout: legal
title: VIRTUAL FPV FLIGHT CONNECTOR — English Documentation
permalink: /README_EN.html
---

# VIRTUAL FPV FLIGHT CONNECTOR

VIRTUAL FPV FLIGHT CONNECTOR is a browser-based virtual FPV flight simulator. It combines a user-provided Google Maps Platform API key with an FPV controller or gamepad to provide virtual flight over Google Photorealistic 3D Tiles.

**Original creator and primary developer:** [Cha Daewoon (@chadaewoon)](https://github.com/chadaewoon)

> **Safety notice:** This project does not communicate with or control a real drone. Do not use it for real navigation, flight training, airspace checks, or operational decisions.

The project is not affiliated with, endorsed by, sponsored by, or certified by Google or Cesium.

[한국어 README](https://github.com/chadaewoon/virtual-fpv-flight-connector#readme)

## Screens

![Start screen](media/start-screen.jpg)

| | |
|---|---|
| ![New York · Manhattan](media/flight-new-york.jpg) | ![Paris · Eiffel Tower](media/flight-paris.jpg) |
| ![London · Westminster](media/flight-london.jpg) | ![Rome · St. Peter's Basilica](media/flight-rome.jpg) |

![Tokyo · Tokyo Tower](media/flight-tokyo.jpg)

**[Watch the flight clip (25 s)](media/preview.mp4)**

The 3D map background is Google Photorealistic 3D Tiles. Google Maps, data-provider, and Cesium attributions remain visible in every screen shown here.

## Features

- FPV controller and USB gamepad input
- Automatic controller detection, calibration, and axis mapping
- Normal and Manual (Acro) virtual-flight modes
- Worldwide virtual flight over Google Photorealistic 3D Tiles
- Additional launch points specified only with numeric latitude and longitude
- Korean, English, Japanese, Simplified Chinese, and Traditional Chinese UI
- Persistent on-screen Google Maps, data-provider, and Cesium attributions
- No photo capture, video recording, map extraction, or map-content storage feature

## Run on the web

[Open VIRTUAL FPV FLIGHT CONNECTOR](https://chadaewoon.github.io/virtual-fpv-flight-connector/)

1. Enter your own Google Maps Platform API key.
2. Choose whether to save the key. Do not save it on a public or shared computer.
3. Connect a controller by USB and move a stick.
4. Select a launch point and aircraft, then choose `ARM · TAKE OFF`.

The API key is not sent to a project-operated server. It is used by the browser when requesting map data from Google Maps Platform. If saving is selected, the key remains in that browser's local storage. The key field is masked by default and becomes visible only while the user activates `Show key`.

## Downloadable edition

Download `virtual-fpv-flight-connector-v0.48-public.html` from GitHub Releases and open it in a browser. No installer is required.

The downloadable file still needs internet access. It retrieves Google 3D map data and obtains CesiumJS, fonts, and the official Google Maps attribution logo from this project's GitHub Pages site. If the repository name changes or Pages is disabled, an earlier downloaded file may stop working.

Website-restricted API keys can behave unreliably when a browser opens the file through `file://`, because the browser may omit origin information. The HTTPS GitHub Pages edition is recommended.

## Prepare a Google API key

Each user must use a separate key associated with the user's own Google Cloud project and billing account.

Recommended controls:

1. Create a dedicated key.
2. Enable only the **Map Tiles API**.
3. Apply a **website** application restriction.
4. Allow only the HTTPS GitHub Pages origin.
5. Apply an API restriction for **Map Tiles API** only.
6. Configure daily quotas and billing alerts.

The key owner is responsible for usage and charges. Never publish a key in source code, Issues, screenshots, or videos.

> **EEA limitation:** Google states that Photorealistic 3D Tiles are unavailable to projects linked to an EEA billing account in the affected circumstances. See Google's [EEA Map Tiles information](https://developers.google.com/maps/comms/eea/map-tiles).

## Basic controls

| Input | Action |
|---|---|
| `M` | Toggle Normal and Manual (Acro) mode |
| `R` | Reset flight state |
| `W/A/S/D` | Horizontal keyboard movement in Normal mode |
| `Space / Shift` | Ascend / descend in Normal mode |
| Mouse wheel | Adjust speed or camera angle |
| `Esc` | Return to the start menu |

Controller axis layouts vary. Review automatic calibration and mapping after the first connection.

## Privacy and external services

The current release has no project-operated backend, account system, or analytics service. CesiumJS 1.142, IBM Plex Mono, and the official Google Maps attribution logo are self-hosted in the repository. The browser contacts Google Maps Platform for map data and GitHub Pages for project files.

## Documents

- [Terms of Use](https://chadaewoon.github.io/virtual-fpv-flight-connector/TERMS_EN.html)
- [Privacy Notice](https://chadaewoon.github.io/virtual-fpv-flight-connector/PRIVACY_EN.html)
- [Third-Party Notices](https://chadaewoon.github.io/virtual-fpv-flight-connector/THIRD_PARTY_NOTICES_EN.html)
- [Security Policy](https://chadaewoon.github.io/virtual-fpv-flight-connector/SECURITY_EN.html)
- [Contributing](https://chadaewoon.github.io/virtual-fpv-flight-connector/CONTRIBUTING_EN.html)
- [Asset Provenance](https://chadaewoon.github.io/virtual-fpv-flight-connector/ASSET_PROVENANCE_EN.html)
- [Changelog](https://chadaewoon.github.io/virtual-fpv-flight-connector/CHANGELOG_EN.html)
- [GitHub Publishing Guide (repository-owner document)](https://github.com/chadaewoon/virtual-fpv-flight-connector/blob/main/GITHUB_PUBLISHING_GUIDE_EN.md)

## License

Project-authored code is released under the [MIT License](LICENSE). Google Maps content, Google and Cesium marks, CesiumJS, IBM Plex Mono, and all other third-party components remain subject to their owners' separate terms and licenses.

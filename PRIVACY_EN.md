---
layout: legal
title: Privacy Notice (English)
permalink: /PRIVACY_EN.html
---

# Privacy Notice

Effective date: August 2, 2026  
Applicable release: VIRTUAL FPV FLIGHT CONNECTOR v0.48 public release

This Notice describes the current public release, which has no project-operated backend, account system, advertising, or analytics. It must be revised if those features are added.

“Project Operator” means **Cha Daewoon (@chadaewoon)**, owner and maintainer of the official repository `chadaewoon/virtual-fpv-flight-connector`.

> **Summary:** The Project Operator does not receive your API key, coordinates, controller input, or usage logs. Your browser contacts Google Maps Platform for map data and GitHub Pages for program and static files. A key remains in the browser only when you explicitly choose to save it.

## 1. Information collected by the Project Operator

The current code does not send API keys, coordinates, controller input, or usage records to the Project Operator and does not create user accounts. Hosting providers may process standard network information such as IP address, access time, and browser details under their own privacy policies.

## 2. Information stored in the browser

| Item | Local-storage key | Purpose | Deletion |
|---|---|---|---|
| UI language | `fpvEarthLang` | Remember language choice | Clear browser site data |
| Google API key | `fpvEarthKey` | Optional key reuse | **Delete saved key** or clear site data |
| Controller mapping | `fpvEarthGpMap` | Remember axes and buttons | Clear browser site data |

Saving the API key is optional. Do not save it on a public or shared computer. Anyone with access to the same browser profile, and scripts running in the same site origin, may be able to read stored information. The input field is masked by default but masking does not encrypt stored data.

## 3. External services

### Google Maps Platform

Google may receive the API key, IP address, request and browser information, selected coordinates, and map viewport information while delivering map content. The program does not use the browser Geolocation API; coordinates are selected or entered by the user as virtual launch points.

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Google Maps End User Additional Terms](https://maps.google.com/help/terms_maps/)
- [Google Maps Platform EEA Terms](https://cloud.google.com/terms/maps-platform/eea)

EEA billing accounts are subject to separate terms and service limitations, and Photorealistic 3D Tiles may be unavailable.

### GitHub Pages

GitHub delivers the web application, CesiumJS, fonts, and documentation and may process standard hosting logs and security information. The downloadable edition also obtains renderer and font files from the project Pages site.

- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)

### Attribution logo

v0.48 includes an unmodified official `Google Maps` attribution logo supplied by Google and serves it from the project Pages site. No separate request to a Cesium image host is needed for the logo. Dynamic tile-specific data attributions are received from Google Maps Platform and displayed by CesiumJS.

CesiumJS and IBM Plex Mono are hosted in the official repository; the current release does not execute code from `cesium.com` or load Google Fonts.

## 4. Controller information

Gamepad axes and button input are used locally for virtual-flight calculations. Real-time controller input is not sent to the Project Operator. Only the saved controller mapping may remain in browser local storage.

## 5. Retention and deletion

The Project Operator does not retain user-account data because none is collected on a project backend. Browser local-storage entries remain until deleted by the user or removed with the browser profile or site data. External providers apply their own retention and deletion policies.

## 6. International processing

The browser may connect directly to providers located outside the user's country. The Project Operator does not receive that traffic on a separate project server, but each provider processes information under its own policies and applicable law.

## 7. Children

The project is not designed to collect children's personal information. Minors should review Google Cloud account and billing conditions with a parent or guardian.

## 8. Forks and modified distributions

Third-party forks or modified builds may add different data-processing behavior. This Notice applies only to the stated release from the official repository.

## 9. Changes and contact

Changes will be reflected in the effective date and repository history. Use GitHub Issues for non-sensitive privacy questions. Do not post API keys or personal information publicly; use the private process in [SECURITY_EN.md](https://chadaewoon.github.io/virtual-fpv-flight-connector/SECURITY_EN.html) for security matters.

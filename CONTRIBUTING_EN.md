---
layout: legal
title: Contributing
---

# Contributing

[한국어 기여 안내](https://chadaewoon.github.io/virtual-fpv-flight-connector/CONTRIBUTING.html)

Thank you for your interest in VIRTUAL FPV FLIGHT CONNECTOR. Legal, attribution, privacy, accessibility, and security requirements are treated as core product requirements.

## Before starting

- Open an Issue explaining the purpose and scope.
- Keep small changes focused on one subject.
- Prove the license and provenance of any third-party code, image, audio, data, or model.
- Contributions must be distributable under the project's MIT License unless clearly isolated under a compatible third-party license.

Never include a real Google API key, Cloud or billing data, personal information, unlicensed material, copied Google map imagery, or a map-data dump.

## Required Google-policy safeguards

- Keep `showCreditsOnScreen = true`.
- Do not hide, alter, block, overlap, or obscure Google Maps, data-provider, or Cesium credits.
- Do not add map extraction, analysis, long-term storage, offline caching, or rehosting.
- Do not imply real-drone control, navigation, or training capability.
- Do not add photo/video capture or map-content export without a new policy and legal review.

## Localization and accessibility

User-visible UI changes must update Korean, English, Japanese, Simplified Chinese, and Traditional Chinese together. Legal and security notices must retain their meaning.

Keyboard access, visible focus, accessible names, dialog focus containment, and reasonable narrow-screen layout must be preserved.

## Test checklist

- Check embedded JavaScript syntax.
- Confirm that no API key is present in source.
- Confirm Korean default and all language switches.
- Test key save, reveal/hide, and deletion.
- Test keyboard and gamepad input.
- Review the start screen on a narrow viewport.
- During live tiles, confirm that all credits remain visible and unobscured.
- Review the browser console for new errors.

Pull Requests should state purpose, user impact, tests performed, and any asset or dependency change. Highlight legal, privacy, attribution, accessibility, or security impact.

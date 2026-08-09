# GitHub Publishing Guide

[한국어 게시 안내](GITHUB_PUBLISHING_GUIDE_KO.md)

This guide is for the repository owner. Do not place a real API key anywhere in the repository.

## 1. Upload the release folder

Upload the contents of `github-release-v0.48/` to the root of the public repository `chadaewoon/virtual-fpv-flight-connector`. Confirm that `index.html`, `lib/`, `assets/`, and the documentation files are at repository root.

## 2. Enable GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**.
4. Save and wait for GitHub to display the public URL.

Expected URL:

```text
https://chadaewoon.github.io/virtual-fpv-flight-connector/
```

## 3. Verify before announcing

- Open the Pages URL in a private browser window.
- Confirm Korean is the default and all five UI languages work.
- Confirm the API-key input is masked and reveal/hide works.
- Confirm saved-key deletion works.
- Use a temporary, restricted test key; never use or record an unrestricted key.
- Start a flight and verify the official Google Maps logo, dynamic data-provider credits, and Cesium credit are visible and unobscured.
- Verify keyboard and gamepad controls.
- Open every Korean and English documentation link.
- Review the browser console and network failures.

## 4. Configure a release

Create a GitHub Release tagged `v0.48` and attach:

```text
release-assets/virtual-fpv-flight-connector-v0.48-public.html
```

Explain that the downloaded file still needs internet access and retrieves runtime assets from the official project Pages site. Recommend the HTTPS Pages edition as the default because website-restricted Google API keys may be unreliable under `file://`.

## 5. Repository settings

- Enable private vulnerability reporting under **Settings → Security** if available.
- Enable Dependabot alerts where applicable.
- Protect the `main` branch if accepting outside contributions.
- Keep Pages, Releases, and the repository name aligned with every absolute URL embedded in the downloadable edition.

## 6. Future update checklist

- Review current Google Maps Platform terms, Map Tiles policy, attribution guidance, and EEA information.
- Review CesiumJS release notes and bundled license files.
- Update version strings, `CHANGELOG` files, `CITATION.cff`, runtime paths, and release filename together.
- Preserve the previous release and make changes in a new version folder.
- Re-run static checks and a live HTTPS smoke test before publishing.

---
layout: legal
title: Security Policy
---

# Security Policy

[한국어 보안 정책](https://chadaewoon.github.io/virtual-fpv-flight-connector/SECURITY.html)

## Supported version

Security updates apply to the latest public release, v0.48. Earlier experimental or development versions are not supported.

The **Project Operator** is Cha Daewoon (@chadaewoon), the owner and administrator of the official `chadaewoon/virtual-fpv-flight-connector` repository.

## Private vulnerability reports

Do not post sensitive details about API-key exposure, key theft, unexpected transmission, script injection, or supply-chain vulnerabilities in a public Issue.

Use **Security → Advisories → Report a vulnerability** in the GitHub repository. If private reporting is not enabled, open a public Issue containing no sensitive reproduction information and request a private contact channel.

Include the affected version, category and likely impact, safe reproduction steps, sanitized screenshots or logs, and an optional mitigation proposal. Never include a real API key, Google Cloud project ID, billing information, or personal information.

## API-key safeguards

- Use a dedicated project key.
- Apply both website and API restrictions.
- Configure daily quotas and billing alerts.
- Never put a key in the repository, an Issue, a Pull Request, a screenshot, or a video.
- Do not save a key on a public or shared computer.
- Use `Delete saved key` on the start screen when finished.
- If exposure is suspected, disable or rotate the key immediately and review usage.

Website restrictions may be unreliable under `file://`; the HTTPS GitHub Pages edition is the recommended default.

## Security scope and controls

CesiumJS and fonts are self-hosted. The official Google Maps attribution logo supplied by Google is also served from the repository. No executable code is loaded from a third-party CDN.

The browser contacts Google Maps Platform for map data and GitHub Pages for program and static files. Vulnerabilities in those services should be reported through their providers' processes, and also to this project when the implementation amplifies the issue.

Current controls include:

- Self-hosted CesiumJS and fonts to reduce third-party CDN dependency and supply-chain risk
- A Content Security Policy limiting script sources and outbound connections
- CSP allowances for `'unsafe-eval'` and `'wasm-unsafe-eval'`, required by the self-hosted CesiumJS 1.142 release build for `Function` construction and WebAssembly. No third-party executable script source is added
- `form-action 'none'`, `base-uri 'none'`, and `object-src 'none'`
- `strict-origin-when-cross-origin` referrer policy
- No project-operated backend, analytics, or account system

Allowing `'unsafe-eval'` for CesiumJS compatibility provides less protection against script-injection attacks than a policy that forbids it. The project therefore avoids executable third-party CDN scripts, never evaluates user input as code, and keeps the self-hosted CesiumJS runtime and project code publicly reviewable in the repository.

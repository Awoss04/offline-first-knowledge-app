# Offline-First Knowledge App

> 🇩🇪 [Deutsche Version](README.de.md)

A GDPR-compliant, self-contained single-page web application with zero external CDN dependencies, an inline Node.js build pipeline, and hardened Apache configuration.

## Problem

Many small knowledge portals and learning tools pull in external fonts, scripts, or analytics CDNs—creating unnecessary GDPR/privacy exposure, breaking offline usage, and requiring complex build or server stacks.

## Solution

This architecture compiles all application code, styles, vector icons, and structured JSON data into **one portable HTML file** that runs offline directly in the browser or on any static web host:

- **100% Offline-First:** Node.js build script (`tools/build.mjs`) inlines JS, CSS, SVG icons, and JSON data into a single HTML output.
- **Zero Third-Party Requests:** No external fonts, CDNs, or tracking scripts—no cookie banner required.
- **Apache Security Hardening:** Includes `deploy/.htaccess` with strict security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, and compression).
- **Accessibility & Persistence:** Semantic HTML5, WCAG 2.1 AA contrast ratios, keyboard navigation, and client-side `localStorage` state.

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/Awoss04/offline-first-knowledge-app.git
cd offline-first-knowledge-app

# 2. Build the self-contained single HTML file
node tools/build.mjs

# 3. Open the generated output locally
open dist/index.html
```

## Project Structure

```text
offline-first-knowledge-app/
├── src/        # Source components (app.js, icons.js, index.template.html)
├── tools/      # Build & inlining engine (build.mjs)
├── data/       # Structured knowledge datasets (JSON)
├── deploy/     # Static hosting configuration (.htaccess)
└── README.md
```

## License

[MIT License](LICENSE) — Copyright (c) 2026 Artur Walz

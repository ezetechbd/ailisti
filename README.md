# AI Listi — Best AI Tools Directory

**Live site: [ailisti.com](https://ailisti.com)**

AI Listi is a curated directory of the artificial intelligence ecosystem. It lists **5,147 AI tools in 163 categories**, plus **574 AI models, 806 AI companies, 222 hardware devices, 113 agent skills and 350 profession guides** — every entry with its official logo, pricing and website link. Visitors can search the catalog by name, category, price and use case on mobile or desktop, with no account required.

This repository contains the complete production website as plain static files, served by GitHub Pages.

## Catalog

| Catalog | Count |
| --- | --- |
| AI tools | 5,147 |
| Categories | 163 |
| AI models | 574 |
| AI companies | 806 |
| Hardware devices & chips | 222 |
| Agent skills | 113 |
| Profession guides | 350 |

*Catalog last updated: November 6, 2026.*

## Features

- **Instant search** across the entire catalog — fully client-side, results update as you type
- **Filters** by category and by pricing (Free / Freemium / Paid)
- **Per-item deep links** — every tool, model, company, hardware device and skill has a shareable URL under `/tools`, `/models`, `/companies`, `/hardware` and `/skills`
- **Built-in AI assistant** that answers questions like *"which tool is best for video generation?"* — it runs entirely in the browser against the embedded catalog: no API key, no account, no network calls
- **Saved list** — bookmark favorite tools; the list is kept in the visitor's browser, never uploaded
- **Light / dark theme** — automatic time-of-day switching plus a manual toggle that is remembered
- **Profession guides** — curated tool collections for 350 specific jobs
- **Owner dashboard** at [`/admin`](https://ailisti.com/admin) for editing listings and managing the review queue; edits stay in the browser's local storage and are not sent to any server
- **No accounts, no tracking** — favorites and preferences never leave the visitor's device (see the [privacy policy](https://ailisti.com/privacy))

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | The entire site in one self-contained file (~4.5 MB): markup, CSS, the vanilla-JS application, the full catalog as embedded JSON, fonts (WOFF2, base64-inlined) and the SVG icon set |
| `404.html` | GitHub Pages fallback that makes client-side deep links work (see below) |
| `CNAME` | Custom domain for GitHub Pages (`ailisti.com`) |
| `privacy.html` | Privacy policy, served at [`/privacy`](https://ailisti.com/privacy) |
| `sitemap.xml` | Canonical URLs for search engines |
| `robots.txt` | Crawler rules |
| `og-image.png` | Social sharing preview image |
| `googlecf55329e3e717661.html` | Google Search Console domain verification |

## How the site works

**One file, no build step, no framework.** `index.html` *is* the website: HTML, CSS, JavaScript, the whole dataset and the fonts are all embedded in it. Any static file host can serve the site, and nothing needs to be installed or compiled. The only external requests the page makes are one hosted app-logo image and outbound links to the tools' own websites.

**Client-side routing.** A History API router serves `/tools`, `/categories`, `/models`, `/companies`, `/professions`, `/hardware`, `/skills`, `/privacy` and the admin view — restoring the right page on load and handling back/forward navigation.

**Deep links on GitHub Pages.** GitHub Pages answers unknown paths with the custom `404.html`. That file remembers the requested URL, forwards to `/`, and the app then restores the original view — so a link such as [ailisti.com/admin](https://ailisti.com/admin) opens the correct page directly instead of an error.

**SEO for a client-rendered site.** The page ships a crawlable `<noscript>` A–Z directory listing every entry as plain text, JSON-LD structured data (WebSite + SearchAction, FAQPage), plus the usual canonical / Open Graph tags, `sitemap.xml` and `robots.txt`.

## Deploying updates

The site is published by **GitHub Pages from the `main` branch root**. To ship a change, commit the updated static files to `main`; Pages redeploys automatically, usually within a minute. The custom domain is configured through the `CNAME` file plus the repository's Pages settings — HTTPS is enforced, and `www.ailisti.com` redirects (301) to the apex domain `ailisti.com`.

## Android apps

The same developer publishes two Android apps, both downloadable from the site's home page:

- **AI Listi** (v1.0.3) — the directory as a mobile app, free and account-free. The APK is hosted on this repository's [`App` branch](https://github.com/ezetechbd/ailisti/tree/App); the site's *Download APK* button points at the [raw APK file](https://github.com/ezetechbd/ailisti/raw/refs/heads/App/AIListi_v1.0.3.APK).
- **Eze Code** — write code, run shell commands and compile signed APKs on a mobile device. The site's *Download Now* button triggers a direct download from Google Drive.

## Feedback & contact

- Spot a missing tool or an outdated listing? [Open an issue](https://github.com/ezetechbd/ailisti/issues) on this repository.
- Developed by SHARIF (EZETech BD) · © 2026 · [YouTube](https://www.youtube.com/@ezetechbd) · [Facebook](https://www.facebook.com/fenisharif) · contacttosharif@gmail.com

*The site's content and design are © 2026 EZETech BD; this repository does not currently declare an open-source license.*

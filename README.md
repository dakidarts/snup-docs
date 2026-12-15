<p align="center">
  <img src="assets/logo.svg" alt="SnUp" width="88" height="88">
</p>

<h1 align="center">SnUp Documentation</h1>

<p align="center">
  The complete buyer manual and product guide for <strong>SnUp</strong>, the podcast webapp platform for Django:
  shows, episodes, live rooms, a shop, bookings, a content studio and a full operating console.
</p>

<p align="center">
  <a href="https://snup.dakidarts.com"><img src="https://img.shields.io/badge/docs-snup.dakidarts.com-00CC99?style=for-the-badge" alt="Documentation"></a>
  <a href="https://demo-snup.dakidarts.com"><img src="https://img.shields.io/badge/demo-demo--snup.dakidarts.com-0066CC?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Django-5.2-0C4B33?style=for-the-badge&logo=django&logoColor=white" alt="Django 5.2">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/editions-Dakidarts%20%C2%B7%20Codester%20%C2%B7%20Demo-111814?style=flat-square" alt="Editions">
  <img src="https://img.shields.io/badge/languages-EN%20%C2%B7%20FR%20%C2%B7%20ES%20%C2%B7%20DE%20%C2%B7%20PT%20%C2%B7%20AR-111814?style=flat-square" alt="Languages">
  <img src="https://img.shields.io/badge/themes-light%20%26%20dark-111814?style=flat-square" alt="Light and dark">
  <img src="https://img.shields.io/badge/RTL-Arabic%20ready-111814?style=flat-square" alt="RTL">
</p>

---

## What is SnUp?

SnUp is a production-grade Django 5.2 podcast platform: a public site built from editable CMS sections, a
creator-friendly content studio, a listener account area, a shop with payments, studio booking, an email
studio, first-party analytics, a service desk and a licensing/update pipeline for Dakidarts® buyers.

This repository is the **public documentation site** that ships with the product. It is static HTML, needs no
build step to serve, works from any static host (or even `file://`), and is generated from the main SnUp
checkout so the screenshots and feature notes stay in sync with the code.

## Highlights

| Area | What ships |
| --- | --- |
| **Content Studio** | Every public page, detail template, taxonomy and legal page is a CMS page. Section library with live previews, visual inspector, revisions, soft edit locks, conflict handling, per-language translations with progress, keyboard shortcuts and signed share-preview links. |
| **Podcasts** | Shows, episodes, hosts, playlists, live rooms, listening library, progress, likes, bookmarks, RSS/JSON feeds, chapters, captions, embeds, subscriptions and follower notifications. |
| **Shop & payments** | Products and variants, cart, coupons, gift cards, shipping zones, stock ledger, returns, receipts and Stripe / PayPal / Flutterwave checkout with verified webhooks and refunds. |
| **Email Studio** | Rich-text email blocks, media library images, reusable blocks, campaigns with A/B subject tests, transactional overrides with Django placeholders, and starter templates for every built-in email. |
| **Banners** | Announcement bars and popup templates (card, hero, video) with images, YouTube/Vimeo/MP4 playback, targeting, scheduling, A/B groups, analytics and real dismissal tracking. |
| **Accounts & bookings** | Customer account hub with profile photo and grouped navigation, two-factor auth, OAuth, sessions, privacy export/delete, and a studio booking flow with deposits, rescheduling, waitlists and feedback. |
| **Operations** | Support desk with SLA and reports, content health audit, first-party analytics with conversion goals, banner/sponsor/promo telemetry, media library with a telemetry drawer and lightbox, and S3 + CloudFront storage with CDN-only mode and media sync. |
| **i18n & accessibility** | Six languages with hand-written catalogues (Arabic is RTL), light/dark themes, visible focus, landmarks and reduced-motion support. |

## Screenshots

| | |
| --- | --- |
| ![Studio overview](assets/console-overview.jpg) **Studio overview** | ![Content Studio](assets/content-studio.jpg) **Content Studio** |
| ![Email editor](assets/email-editor.jpg) **Email Studio editor** | ![Media library](assets/media-library.jpg) **Media library** |
| ![Customer account](assets/account.jpg) **Customer account** | ![Account profile](assets/account-profile.jpg) **Profile & photo** |
| ![Storefront](assets/storefront-dark.jpg) **Storefront (dark)** | ![Content health](assets/content-health.jpg) **Content health audit** |

Every screenshot is a real capture from the running SnUp app at 1440×1008. The site includes a lightbox
with zoom controls for every shot.

## Documentation map

| Page | Covers |
| --- | --- |
| [Overview](overview.html) | Product tour and architecture |
| [Features](features.html) | Full capability catalogue with screenshots |
| [Installation](installation.html) | Requirements, setup, environment and first run |
| [Configuration](configuration.html) | Branding, theme, payments, email, storage and auth |
| [Content Studio](content-studio.html) | Pages, sections, media, translations and publishing |
| [Email Studio](email-studio.html) | Templates, blocks, campaigns and transactional overrides |
| [Newsletter](newsletter.html) | Lists, double opt-in, segments and deliverability |
| [Commerce](commerce.html) | Products, checkout, orders, shipping and refunds |
| [Operations](operations.html) | Support, analytics, banners, media and updates |
| [Deployment](deployment.html) | Production hosting, backups and hardening |
| [Licensing](licensing.html) · [Distribution](distribution.html) | Dakidarts® licensing, Codester and the demo edition |
| [Testing](testing.html) · [Reference](reference.html) | Test strategy, commands and reference tables |

## Publish

The site is hosted as a static site (Cloudflare Pages or any equivalent):

- **Repository:** `git@github.com:dakidarts/snup-docs.git`
- **Build command:** none
- **Output directory:** repository root
- **Custom domain:** `snup.dakidarts.com`

Every push to `main` deploys. Links are relative, so the manual also works offline or from any subpath.

## Regenerate

The HTML pages, screenshots and this README are produced from the main SnUp checkout. Do not hand-edit the
generated HTML; change the generator and rebuild.

```bash
cd /path/to/snup

# 1. Capture fresh screenshots from a running SnUp instance
python scripts/capture_documentation_screenshots.py --base-url http://127.0.0.1:8000

# 2. Rebuild the documentation site
python scripts/build_documentation.py

# Codester edition
python scripts/build_documentation.py --edition codester
```

Then commit inside this repository and push to `main`.

## Repository layout

```
.
├── index.html              Landing page
├── features.html           Capability catalogue
├── overview.html           Product tour
├── installation.html       Install and first run
├── configuration.html      Settings reference
├── content-studio.html     CMS editor guide
├── email-studio.html       Email templates and campaigns
├── newsletter.html         Lists and deliverability
├── commerce.html           Shop, checkout and fulfilment
├── operations.html         Support, analytics, banners, media
├── deployment.html         Hosting and backups
├── licensing.html          Dakidarts® licensing
├── distribution.html       Editions and distribution
├── testing.html            Test strategy
├── reference.html          Reference tables
├── updates.html            Update centre
├── assets/                 CSS, JS, logos, favicons and screenshots
├── search-index.json       Client-side search index
├── sitemap.xml             Sitemap
├── robots.txt              Crawler rules
├── _headers                Static host headers
└── 404.html                Not-found page
```

## Support

- **Docs:** <https://snup.dakidarts.com>
- **Demo:** <https://demo-snup.dakidarts.com>
- **Publisher:** Dakidarts® · <https://dakidarts.com>

---

<p align="center"><sub>SnUp — podcast platform for Django. Built by Dakidarts®.</sub></p>
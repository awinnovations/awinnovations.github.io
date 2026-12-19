# AgeWell Innovations Website

Live site: **https://awinnovations.org** (hosted on GitHub Pages from `awinnovations/awinnovations.github.io`, branch `main`, folder `/`).

## Key Files & Structure

- `index.html`: Homepage with above-the-fold Brevo signup for the free Scam-Savvy Seniors checklist and overview of AgeWell Innovations.
- `scam-savvy-checklist/index.html`: Dedicated Scam-Savvy Seniors Family Safety Kit lead-magnet landing page with dual-audience paths, Brevo signup, free ungated PDF downloads, and FAQ.
- `guide.html` & `downloads/agewell-voice-cloning-guide.pdf`: Free plain-language voice-cloning scam guide (printable PDF generated from `guide.html` print styles).
- `downloads/agewell-15-minute-holiday-tech-checkup.pdf`: Free 2-page printable 15-Minute Holiday Tech Check-Up PDF.
- `learn/`, `mable-and-mae/`, `notes.html`, `newsletter/`, `join/`, `links/`, `programs/`, `events/`, `faq/`, `about/`, `contact/`, `privacy.html`, `accessibility.html`, `404.html`: Multi-page static site.
- `assets/js/config.js`: Public Brevo form action URL (`newsletterFormAction`). Never put an API key in this repository.
- `assets/js/site.js` & `assets/js/join.js`: Accessible form validation, Brevo AJAX submission (`?isAjax=1`), and GA4 (`G-ME7ZJEWXJD`) conversion events (`generate_lead`, `sign_up`, `file_download`). Never sends PII to Analytics.
- `assets/fonts/`: Self-hosted Fraunces and Atkinson Hyperlegible Next (SIL Open Font License 1.1).
- `CNAME`: `awinnovations.org` (custom domain with HTTPS enforced).
- `robots.txt` & `sitemap.xml`: Open for indexing (`Allow: /`) and pointing to `https://awinnovations.org/sitemap.xml`.
- `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`: Site icons.

## Local Preview & PDF Regeneration

```bash
python3 -m http.server 8765
# Open http://127.0.0.1:8765/
```

To regenerate `downloads/agewell-voice-cloning-guide.pdf` from `guide.html` while the local server is running:

```bash
google-chrome --headless=new --no-pdf-header-footer \
  --print-to-pdf=downloads/agewell-voice-cloning-guide.pdf \
  http://127.0.0.1:8765/guide.html
```

## Rollback

Use `git revert <commit>` on a branch or redeploy the previous commit. Never push directly to `main` without review.

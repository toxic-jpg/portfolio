# Portfolio

A clean, single-page portfolio website for Heart — BSIT student and software developer.

## Quick Start

```bash
# Open directly in browser
start index.html

# Or serve locally
python -m http.server 8000
# Then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push the static site files to GitHub. The homepage uses `portfolio.css`, and several project demos share `styles.css`.
2. Go to repo **Settings → Pages → Source** and select `main` branch
3. Your portfolio will be live at `https://yourusername.github.io/repo-name/`

## Before Publishing

- [x] Email — set to `heartlawrencecandelario@gmail.com`
- [ ] Copyright name — update `© 2026 Heart` in the footer if you want a different name
- [ ] GitHub link — already points to `toxic-jpg`

## Sections

- **Hero** — Name, developer profile, and a link to selected work
- **About** — Background + focus areas
- **Projects** — Five selected projects with links to their GitHub repositories
- **Skills** — Languages, frameworks, tools
- **Contact** — Email link and freelance pricing

## Project Demos Included

All demos are real, working subfolders in this repo:

| Project | Path |
|---------|------|
| ScholarOS | `scholaros/` |
| BuddySplit | `BuddySplit/` |
| PennyPinch | `pennypinch/` |
| CSV Data Cleaner | `python-csv-cleaner_20261024_1555/` |
| CF7 → Google Sheets | `wp-contact-form-7-google-sheets_20261024_1555/` |
| Shopify Section Builder | `test_shopify_demo/` |

## Tech Stack

- Pure HTML5 + CSS3 (no frameworks)
- Google Fonts: Inter + JetBrains Mono, with system fallbacks
- Native links for in-page navigation, with no JavaScript required
- Responsive (mobile-first breakpoints)
- Accessibility: skip link, ARIA labels, keyboard navigation, reduced motion support

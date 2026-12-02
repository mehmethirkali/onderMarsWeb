# ÖNDER MARS — Training Content Website

Source of **[mars.onder.org.tr](https://mars.onder.org.tr)**, the website hosting the training materials of ÖNDER Gençlik's **MARS** youth program. The content itself is in Turkish.

The site is organised by program term (2024–2025, 2025–2026). Each term has pages per training topic, such as International Law, Media & Communication, Economics & Trade, Arts & Crafts, Literature, Sustainability and Industry & Technology, with speaker profiles and downloadable PDF resources.

## Tech stack

- [MkDocs](https://www.mkdocs.org/) with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- Plugins: social cards, glightbox (image lightbox), PDF embedding, open-in-new-tab
- Custom styling in `docs/assets` and theme overrides in `docs/custom`
- Deployed to GitHub Pages by GitHub Actions on every push to `main`

## Project structure

```
docs/
├── index.md, about.md     # home and about pages
├── 2024-2025/             # previous term content
├── 2025-2026/             # current term content
└── assets/, custom/, img/ # styles, theme overrides, images
mkdocs.yml                 # site config and navigation
```

## Run locally

```bash
pip install mkdocs-material "mkdocs-material[imaging]" mkdocs-pdf mkdocs-open-in-new-tab mkdocs-glightbox
mkdocs serve
```

Then open http://127.0.0.1:8000.

## Adding a new page

1. Create a Markdown file in the current term's folder, e.g. `docs/2025-2026/new-topic.md`.
2. Add it to the `nav:` section of `mkdocs.yml`.
3. Push to `main`. The workflow rebuilds and deploys the site.

# Simple Machine Hugo Theme — Agent Guide

## Quick Facts

- **Hugo binary**: `/tmp/hugo` (not globally installed), v0.148.2+extended
- **Theme location**: `themes/simple-machine/` — root `layouts/` and `static/` are unused
- **Content**: one Markdown file per machine in `content/`; `slug` field controls URL (`/<slug>/`)
- **Images**: source photos in `assets/images/` (NOT `static/`); Hugo resizes at build time
- **QR codes**: generated natively by Hugo via `images.QR` at build time (no Node/npm)
- **baseURL** (`https://retrocorner.loide.net/`) is the single source of truth for all URLs

## Commands

```bash
hugo server -D    # dev server with drafts + live reload
hugo --gc         # production build (must finish with no warnings)
```

## Critical Conventions

- **Slugs are permanent** — never change a published slug; it breaks all links/QR codes
- **Draft control**: `draft: true` hides from homepage/production; `hugo server -D` still shows it
- **Image rule**: `<img>` must NOT have `width`/`height` attributes — CSS handles sizing via `aspect-ratio: 1/1`
- **Photos**: missing files in `assets/images/` render as no image (nil-safe), no error
- **Git ignored**: `/public/`, `/.hugo_build.lock`, `/resources/_gen/`, `.cache/`, `.local/`, `.npm/`
- **No tests/linter/CI** — verify by serving locally and checking browser behavior

## Front Matter (required)

```yaml
make: "Acme"
model: "Widget 2000"
release_year: 1987
processor: "Intel 8088"
ram: "640 KB"
storage: "20 MB"
slug: "acme-widget-2000"      # lowercase ASCII, digits, hyphens only — NEVER CHANGE
draft: false
image: "images/acme-widget-2000.jpg"   # optional, relative to assets/
wikipedia: "https://..."                # optional, renders as centered link
demozoo: "https://demozoo.org/..."      # optional, renders beside Wikipedia
```

Extra fields render as plain key–value rows after the fixed six.

## Deployment

- GitHub Actions (`.github/workflows/hugo.yml`) builds and deploys to Pages
- **GitHub Pages source must be set to "GitHub Actions"** (currently "Deploy from a branch" / Jekyll — live site renders empty)
- Hugo version in CI: 0.165.0 (differs from local `/tmp/hugo`)

## Theme Toggle

- Defaults to dark for new visitors (no localStorage = dark)
- Toggle persists via `localStorage` (`data-theme` on `<html>`)
- JS in `themes/simple-machine/static/js/theme.js`

## Print Styles

- `@page { size: A5 portrait; margin: 12mm; }`
- Hides nav, footer, toggle, print button, back link, Wikipedia link
- Black on white output
# CLAUDE.md

## Project Overview

Personal portfolio site for Dave Beazer — a contract software engineer. The site lives at [davebeazer.dev](https://www.davebeazer.dev/).

## Architecture

The project is mid-migration from Next.js + Strapi CMS to a **static no-framework site** (plain HTML, CSS, vanilla JS).

- **`/static/`** — the live site: one page (since 2026-12-04, replacing the chat hero)
  - `index.html` — every answer on one page, semantic HTML, works without JavaScript
  - `styles.css` — monochrome, system font, light/dark from the OS; no fonts or scripts load from elsewhere
  - One inline script: the "Available from" quarter and press-and-hold on the photo. Keep it that small.
- **`/src/`** — legacy Next.js site (kept for reference, will be removed)
- **`/dwjb-api/`** — legacy Strapi CMS backend (no longer needed)
- **`/public/`** — shared assets (images, SVGs) used by both old and new sites

## Design System

Since 2026-12-04 the site is "Apple meets Ansel Adams": one page, strictly monochrome.

- **Colour:** none. Black hero always; the page below is white, or black in dark mode (follows the OS).
  The old purple/mint/melon palette and Paytone One are retired.
- **Type:** the device's system face (`-apple-system` / SF Pro first). No web fonts; nothing loads
  from another host. Keep it that way: the footer promises it.
- **The print:** `images/coast-silver.jpg` is made from `coast-colour.jpg` with ffmpeg (red-filter
  channel mix, S-curve, vignette, grain). The command is in `docs/WORKLOG.md` (2026-12-04). It
  develops up from white on load; hold or hover shows the colour original.
- **Zone scale:** the contents list uses grey swatches stepping from Zone II to Zone VIII.
- Motion: one effect only (the develop), off under prefers-reduced-motion.

## Content Guidelines

- Position Dave as a **senior contractor**, not a junior developer
- Do NOT list every position held — keep it high-level
- Do NOT mention AI tooling, Claude, or any AI assistants anywhere in site content
- **Do NOT name specific clients or employers** in site copy — describe work by *kind* (clinical portal, real-time video, sports-data platform), not by *brand*. This is a hard rule. See [docs/wiki/brand.md](docs/wiki/brand.md) for fuller context
- The "How I Work" section replaces a traditional experience timeline

## Living wiki

Working notebook lives under `docs/`. Vision, brand, decisions, feature specs, and per-feature stakeholder HTML overviews. Browse it locally with:

```bash
cd docs && python3 -m http.server 8081
```

Slash commands available: `/wiki-update`, `/wiki-query`, `/wiki-ingest`, `/wiki-idea`, `/wiki-lint`, `/pickup`. They operate on `docs/wiki/*` regardless of project name.

## Build & Deploy

No build step required. The `/static/` directory can be served from any static host. Currently the production site still runs the legacy Next.js version on Vercel.

## Key Commands

```bash
# Bring up both static site (8080) and wiki viewer (8081) at once
npm run dev

# Or individually
npm run dev:site   # http://localhost:8080/
npm run dev:docs   # http://localhost:8081/

# Stop a stuck pair
npm run stop
```

Ports are documented (with neighbour awareness across scraps / enable-platform / pl-docs) in [docs/wiki/architecture.md](docs/wiki/architecture.md#ports).

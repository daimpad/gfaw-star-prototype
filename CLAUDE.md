# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repo is mainly a **pre-built, static output artifact** (plus a few hand-maintained files, see below): a single self-contained `index.html` (~1MB, minified React app bundled by Vite, fonts inlined) that serves as a clickable UI mockup of the "STAR" sustainability tool frontend. There is no source code, no `package.json`, and no build tooling here — the entire app (JS + CSS) is inlined into `index.html` so it opens directly via `file://` with no server, no install step, and no dependencies. All data in the mockup is mocked; there is no backend and no real data.

Because there is nothing to compile, lint, or test in this repo, there are no build/lint/test commands to run here. Do not attempt to `npm install` or add tooling to this repo — it is intentionally just the built output.

## Where the actual source lives

The real source code is in a **separate, sibling repository/directory called `cse-star-app/`**, which is not part of this repo. Per `README.md`, updating the mockup means building it there and copying the output in:

```bash
cd cse-star-app
npm run build:prototype
cp dist/index.html ../prototype/index.html
```

If asked to change actual application behavior (not just the static artifact), that work belongs in `cse-star-app/`, not here — check whether that repository is available/added to the session before assuming changes can be made in-place. Editing the minified `index.html` directly by hand is not viable for real feature work; it should only be treated as a build output to be replaced wholesale.

## Files that are *not* build output

Besides the built `index.html`, the repo holds a few files that are maintained directly here:

- **`kommentare.js` / `kommentare.css`** — a vendored copy of the comment tool from `daimpad/kommentator` (MIT; vanilla JS, no build). It lets reviewers highlight text on the prototype page, attach comments, and export/merge them as JSON; state lives only in memory (no server, no `localStorage`). Update it by copying newer versions of both files from that repo, not by editing them here. All its CSS is scoped under the `kommentare-` prefix.
- **`kommentare-star.css`** — STAR-specific overrides for the comment tool, loaded after `kommentare.css`: STAR green instead of the tool's default purple, and the floating button and menu moved to the bottom left (above the sidebar's `gfaw.eu` link on desktop; at ≤ 980 px raised above the sticky question bar of "STAR ausfüllen", slightly smaller at ≤ 820 px), because the right side holds the question navigator, "Weiter" and the audit page's "Maßnahmen" tab. Put any further adjustments to the comment tool here.
- **The kommentator snippet at the end of `index.html`** (between `<!-- kommentator -->` and `<!-- /kommentator -->`, just before `</body>`) links `kommentare.css`, `kommentare-star.css` and `kommentare.js`, and calls `Kommentare.init({ container: 'body', notes: 'floating', toolbarMode: 'floating', ... })` 250 ms after `load`, once the React app has rendered. When `index.html` is replaced by a new build, check that this snippet is still there and that the comment tool still starts.
- **`fragebogen/index.html`** — a small, hand-written static page. The questionnaire for content approval (GfaW, as of July 2026) is closed; the page now only says so and links back to the prototype (`../`). Its styling is inline and independent of the app.

## Deployment

`.github/workflows/static.yml` deploys the repository root as-is to GitHub Pages on every push to `main` (or manually via `workflow_dispatch`). It uploads the entire repo directory (`path: '.'`) and publishes it — so `index.html` is served directly with no build step in CI. Pushing an updated `index.html` to `main` is the entire release process for this mockup.

## Mockup feature scope (for context when reviewing/discussing the UI)

Per `README.md`, the prototype covers: login/role selection (Kunde/Auditor/Admin), an overview/dashboard, STAR form-filling (live star rating visualization, progress state, local mock AI suggestions), report import (CSRD/VSME) with mapping suggestions, a star chart (6 real CSE categories with sliders), an audit flow (5 ratings, 3 verification methods, deviation banners, completion flow), controlling/CO₂ mock charts, a report preview, and a company profile section (company type + FTE count).

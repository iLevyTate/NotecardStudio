# Notecard Studio

A self-contained client-side notecard / flashcard application.

## Live site

Deployed via GitHub Pages from the `main` branch:

**https://ilevytate.github.io/NotecardStudio/**

## How it works

The entire app lives in a single `index.html` file with inlined styles, scripts, and assets — no build step, no server. Open the file directly in any modern browser, or visit the live URL above.

## Deployment

- `index.html` is served at the site root.
- `.nojekyll` disables Jekyll processing so files/folders starting with `_` are served as-is.
- Any push to `main` redeploys automatically.

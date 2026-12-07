---
type: Architecture
description: Structure and data flow of the reopen-recent-urls userscript.
tags: [userscript, architecture]
sources: [reopen-recent-urls.user.js]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

One file: `reopen-recent-urls.user.js`. It runs on `*://*/*` at `document-idle`.

## Data

- Storage key `recent-urls` via `GM_getValue` / `GM_setValue`.
- Value is an array of `{ url, title, timestamp }`, newest first.
- `save()` truncates to `MAX = 30`.

## Recording

- `record()` runs on `beforeunload` and `pagehide`.
- It skips empty, `about:` and `chrome:` URLs.
- It removes any entry with the same URL, then puts the current page first.

## Overlay

- `showOverlay()` builds a fixed full-screen backdrop and a dark panel.
- Each row shows title, relative age (`fmtAge`) and URL. Text is set with `textContent`.
- Clicking a row calls `GM_openInTab(url, { active: true, insert: true })` and closes the overlay.
- `Esc` or a click on the backdrop closes it.

## Menu

- `Show recent URLs` opens the overlay.
- `Clear recent URLs` saves an empty list and redraws the overlay if open.

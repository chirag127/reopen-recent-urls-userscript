---
type: Reference
description: Design decisions evident in the reopen-recent-urls code.
tags: [userscript, decisions]
sources: [reopen-recent-urls.user.js]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- UI opens only from the manager menu. No on-page launcher. This matches the collection AGENTS.md rule against unsolicited UI.
- Both `beforeunload` and `pagehide` record the page. `pagehide` covers Safari and bfcache cases.
- Dedupe by URL; the most recent visit wins.
- Fixed size of 30 entries keeps storage small.
- Storage uses `GM_setValue`, so it survives restarts but does not sync across devices.
- Row text uses `textContent` to avoid injecting page titles as HTML.

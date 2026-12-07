---
type: Reference
description: Commands to check the script and the menu commands it registers.
tags: [userscript, commands]
sources: [reopen-recent-urls.user.js]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

This repository has no `package.json`, build or tests.

## Syntax check

```sh
node --check reopen-recent-urls.user.js
```

Healthy output: nothing, exit code 0. Verified on 2026-12-07.

The parent collection ([chirag127/userscripts](https://github.com/chirag127/userscripts)) runs `pnpm run validate` for metadata checks. See its AGENTS.md.

## Menu commands (in the userscript manager)

| Entry | Effect |
|---|---|
| `Show recent URLs` | Opens the overlay. |
| `Clear recent URLs` | Empties the buffer. |

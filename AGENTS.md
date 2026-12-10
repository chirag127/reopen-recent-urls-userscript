# reopen-recent-urls

A single-file userscript for Tampermonkey, Violentmonkey and ScriptCat.
It keeps a ring buffer of the last 30 URLs you left, across all tabs.
A manager menu command opens an overlay to reopen any of them in a new tab.

This repo is a child of the userscripts collection
(`chirag127/userscripts`, mounted at `scripts/reopen-recent-urls`).
The collection's `AGENTS.md` rules apply here too.

## Layout

- `reopen-recent-urls.user.js`: metadata block plus all code.
- `okf/`: knowledge bundle. Start at `okf/index.md`.
- `README.md`: user-facing install and behavior.
- `LICENSE`: MIT.

## Commands

There is no `package.json`, build, test suite or CI in this repo.

Syntax check (doubles as build, test and lint here):

```sh
node --check reopen-recent-urls.user.js
```

Healthy output: nothing, exit code 0.

Metadata validation runs in the parent collection:

```sh
pnpm run validate
```

Run it from the collection root, not from this repo.

## Constraints

- Keep it one file. No bundler, no dependencies.
- Bump `@version` on every user-visible change. Managers only install an
  update when `@version` goes up.
- Keep `@updateURL` and `@downloadURL` pointing at `main` of
  `chirag127/reopen-recent-urls-userscript`.
- UI opens only from the manager menu. No floating launcher or unsolicited
  panel on publisher pages.
- Closing the overlay must leave the page as it was.
- Set page-derived text (titles, URLs) with `textContent`, never `innerHTML`.
- Keep the feature free. No paid service or API key.
- Commit and push here first, then update the collection gitlink.

## Knowledge

Architecture, commands and design decisions: `okf/index.md`.

> Maintained in [chirag127/reopen-recent-urls-userscript](https://github.com/chirag127/reopen-recent-urls-userscript). [Install](https://raw.githubusercontent.com/chirag127/reopen-recent-urls-userscript/main/reopen-recent-urls.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# reopen-recent-urls

[⭐ Star this Repo ⭐](https://github.com/chirag127/reopen-recent-urls-userscript)

Keeps a rolling ring-buffer of the last 30 URLs you left (tab close, navigation or refresh) across all tabs. Open the menu to see the list; click any entry to reopen it in a new tab. Survives browser restart via `GM_setValue`.

## Install

[Click here to install in Tampermonkey / Violentmonkey / ScriptCat](https://raw.githubusercontent.com/chirag127/reopen-recent-urls-userscript/main/reopen-recent-urls.user.js)

Your userscript manager checks `@updateURL` and installs an update only when `@version` goes up (currently `0.1.0`). Pushes that do not bump `@version` are not delivered.

## Behavior

1. Every page you leave (tab close, navigation, refresh) is pushed onto a shared ring-buffer
2. Buffer holds the 30 most-recent URLs, deduped by URL (most-recent wins)
3. Open Tampermonkey/Violentmonkey/ScriptCat menu → `Show recent URLs`
4. Overlay lists title + relative age + URL — click to reopen in a new tab
5. `Esc` or click outside the panel to close

## Menu commands

| Entry | What it does |
|---|---|
| `Show recent URLs` | Opens the overlay |
| `Clear recent URLs` | Wipes the buffer |

## Run and test

There is no build step and no test suite. The repository has one script file: `reopen-recent-urls.user.js`.

Syntax check (offline):

```sh
node --check reopen-recent-urls.user.js
```

No output and exit code 0 means the file parses.

## Configuration

Constants at the top of the script:

- `KEY = 'recent-urls'`: the `GM_setValue` storage key.
- `MAX = 30`: buffer size.

## Project layout

- `reopen-recent-urls.user.js`: the userscript (metadata block plus code).
- `okf/`: knowledge bundle. Start at `okf/index.md`.
- `LICENSE`: MIT.

## Known limitations

- Storage is per-userscript-manager, not synced across devices
- `beforeunload` doesn't always fire in Safari — `pagehide` covers most cases but a hard-kill of the browser process may lose the last entry
- `about:` / `chrome:` URLs are skipped (userscripts can't run there anyway)
- Buffer is global across all sites (matches `*://*/*`) — that's the point

## License

MIT. See [LICENSE](LICENSE).

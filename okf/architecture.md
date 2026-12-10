---
type: Reference
description: Structure and runtime flow of li-viewed-capture.user.js.
tags: [userscript, linkedin, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `li-viewed-capture.user.js`, wrapped in an IIFE. No build and no dependencies. `@grant none`, `@noframes`, `@run-at document-idle`. It matches `https://www.linkedin.com/me/profile-views/*`.

## Flow

1. On load it adds a fixed chip button. Clicking it, or pressing Alt+V outside inputs, toggles the panel.
2. Capture runs `run()`. It loops: `capture()`, repaint, scroll by 80% of the viewport, sleep 420-720 ms.
3. `capture()` reads every `a[href*="/in/"]`, strips the query string, and skips URLs already in `rows`. It stores `{url, name, detail}`. `detail` is lines 2-3 of the closest `li` or `div` text.
4. The loop stops after 6 idle rounds (no new rows and unchanged scroll height), or when Stop is pressed.
5. Footer buttons export `profile-views.csv`, `profile-views.json`, or copy URLs to the clipboard.

## State

Rows live in memory only. Reloading the page loses them. The panel shows the last 250 rows, newest first. The header is draggable.

## Files

- `li-viewed-capture.user.js`: the product, referenced by `@updateURL` and `@downloadURL`. It is the only script file.

The v1.0.0 release shipped as `li-viewed-capture-userscript.user.js`. A byte-identical copy under that name was removed on 2026-12-10. Installs that still point at the old name must reinstall from the README link.

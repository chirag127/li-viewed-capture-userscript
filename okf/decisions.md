---
type: Reference
description: Design decisions evident in li-viewed-capture.user.js.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Scroll-driven capture. The list is virtualised, so the script scrolls to make cards exist (source comment in the IIFE).
- Dedupe by profile URL without query string.
- Jittered pacing of 420-720 ms per scroll step, and stop after 6 idle rounds, to keep work bounded.
- Read-only. The script never writes to the account, so no dry-run gate is needed.
- Memory only. No storage APIs; `@grant none`.
- Alt+V is ignored while focus is in an input or textarea.

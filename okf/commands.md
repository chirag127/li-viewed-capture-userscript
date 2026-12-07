---
type: Reference
description: Local checks for li-viewed-capture with healthy output.
tags: [userscript, commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, no test suite. Run from the repository root.

## Syntax check

```sh
node --check li-viewed-capture.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

This checks syntax only, not live-site behavior.

## Copy parity check

```sh
cmp li-viewed-capture.user.js li-viewed-capture-userscript.user.js && echo SAME
```

Healthy output (verified 2026-12-07):

```text
SAME
```

## Manual check

Install through the [install guide](https://github.com/chirag127/userscript-install-guide). Open the profile-views page, press Alt+V, Capture, and watch the console for errors.

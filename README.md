> Maintained in [chirag127/li-viewed-capture-userscript](https://github.com/chirag127/li-viewed-capture-userscript). [Install](https://raw.githubusercontent.com/chirag127/li-viewed-capture-userscript/main/li-viewed-capture.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# LinkedIn Viewed Capture

Captures the who-viewed list before LinkedIn truncates it, paging and deduping into an exportable table.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/li-viewed-capture-userscript/main/li-viewed-capture.user.js
```

## Usage

Open the profile-views page, press the 👁 chip (Alt+V), Capture, then export.

- Capture scrolls the page and collects each `/in/` profile link once.
- Stop ends the scroll loop. It also stops on its own after 6 idle rounds.
- CSV and JSON download `profile-views.csv` or `profile-views.json`. Copy puts the URLs on the clipboard.

## Configuration

None. There are no settings. Data stays in memory until the page reloads.

## Test

```sh
node --check li-viewed-capture.user.js
```

This checks syntax only. See [okf/commands.md](okf/commands.md).

## Layout

- `li-viewed-capture.user.js`: the userscript (the product).
- `li-viewed-capture-userscript.user.js`: identical copy.
- `okf/`: knowledge bundle ([index](okf/index.md)).
- `AGENTS.md`: agent rules.

## Limits

- Free tier only shows a recent slice; older viewers are behind premium
- Virtualised list, so scrolling is required
- Names come from whatever the card renders

## Risk

Gray: read-only harvest of your own data.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).

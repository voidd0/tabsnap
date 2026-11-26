# tabsnap

Format a browser tab list as markdown, plain text, JSON or a readme. Use it to turn a JSON list of tabs into something you can paste into an issue, a chat or a project readme.

[![npm](https://img.shields.io/npm/v/@v0idd0/tabsnap?color=00f6d0&labelColor=050914)](https://www.npmjs.com/package/@v0idd0/tabsnap)
[![test](https://github.com/voidd0/tabsnap/actions/workflows/test.yml/badge.svg)](https://github.com/voidd0/tabsnap/actions/workflows/test.yml)
[![license](https://img.shields.io/badge/license-MIT-00f6d0?labelColor=050914)](LICENSE)

## Install

```bash
npm install -g @v0idd0/tabsnap
```

Or run it once without installing: `npx @v0idd0/tabsnap --help`. Needs Node.js 18 or newer. No dependencies.

## Example

A tab list in JSON, as the extension exports it or as you write it. `tabs.json`:

```json
[
  {"title": "Example Domain", "url": "https://example.com/?utm_source=newsletter&id=7", "windowId": 1},
  {"title": "Node.js", "url": "https://nodejs.org/en/", "windowId": 1},
  {"title": "MDN Web Docs", "url": "https://developer.mozilla.org/", "windowId": 2, "pinned": true},
  {"title": "Wikipedia", "url": "https://en.wikipedia.org/?fbclid=abc", "windowId": 2}
]
```

Pinned tabs are skipped by default, and `--strip-tracking` removes parameters such as `utm_source` and `fbclid`. Output from real runs on 2026-11-26:

```console
$ tabsnap --file=tabs.json --strip-tracking
# tab snapshot · 3 tabs
_2026-11-26 12:23:08 UTC_

## window 1 (2)
- [Example Domain](https://example.com/?id=7)
- [Node.js](https://nodejs.org/en/)

## window 2 (1)
- [Wikipedia](https://en.wikipedia.org/)
```

Plain text, one flat list, tracking parameters kept:

```console
$ tabsnap -f plain --file=tabs.json --no-group
Example Domain
  https://example.com/?utm_source=newsletter&id=7

Node.js
  https://nodejs.org/en/

Wikipedia
  https://en.wikipedia.org/?fbclid=abc
```

## Usage

```text
tabsnap: format a tab list as markdown, plain text, json or readme

usage:
  tabsnap [options]                   # reads JSON from stdin
  tabsnap --file=tabs.json            # reads from file
  cat tabs.json | tabsnap -f readme

options:
  -f, --format=<fmt>      one of: markdown, plain, json, readme    (default: markdown)
  -i, --file=<path>       read JSON tab list from file instead of stdin
      --no-group          do not group by window (single flat list)
      --include-pinned    include pinned tabs (default: skip)
      --include-incognito include incognito-window tabs (default: skip)
      --strip-tracking    remove common tracking params from exported urls
  -h, --help              this help
  -v, --version           print version

input shapes accepted:
  [{"title":"...","url":"...","windowId":1,"pinned":false}, ...]
  {"tabs": [...]}
  {"windows": [{"tabs":[...]}, ...]}
  also: { "snapshot_at": "...", "windows": [...] } from a previous tabsnap export

examples:
  tabsnap < tabs.json
  tabsnap --file=tabs.json --format=json --no-group
  curl -s api.example.com/tabs | tabsnap -f readme > snapshot.md

Docs and issues: https://github.com/voidd0/tabsnap
```

## Browser extension

This repository is also the source of the tabsnap browser extension. The folders `chrome/`, `edge/` and `firefox/` each hold one build (manifest, popup and icons); they are not part of the npm package. The extension captures the open tabs of your browser and formats them with the same code as this command line tool. The Firefox build is listed on [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/tabsnap-capture-in-1-click/).

## License

MIT, see [LICENSE](LICENSE).

---

Made by [vøiddo](https://voiddo.com/?src=gh). More command line tools: [voiddo.com/packages](https://voiddo.com/packages/?src=gh).
We also run data scrapers for job boards, shops and ad libraries: [voiddo.com/scrapers](https://voiddo.com/scrapers/?src=gh).

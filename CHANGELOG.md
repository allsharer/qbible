# Changelog

## 1.4.0 — 2026-12-10

- References: `..` works anywhere `-` does, so `joh 2v1..4` is John 2:1-4 and `joh 2:1..`
  reads to the end of the chapter. Before, a trailing `..` was dropped and `joh 2:1..` showed
  only John 2:1. Same change in the Android app's parser.

## 1.3.0 — 2026-11-23

- CLI: `read` may be left out, so `qbible mar 4:15` reads Mark 4:15. A first word that is
  neither a command nor a book gives a clear error (exit status 2).
- References: `Mark 4:1-` reads from verse 1 to the last verse of the chapter (shown as
  `Mark 4:1-41`); `Jude 3-` does the same for single-chapter books. Works in the browser too.
- New book abbreviations `Sol` (Song of Solomon), `Phi` (Philippians, previously ambiguous) and
  `Phl` (Philemon), so every standard three-letter abbreviation is recognised.

## 1.2.0 — 2026-10-13

- `qbible serve` now stops by itself once all of its browser pages are closed. Pages send
  heartbeats; background tabs, reloads and in-app navigation do not stop it, and it only starts
  watching after a page connects. Disable with `--keep-running` or
  `server.exit_when_closed = false`. It is always off on non-loopback addresses.
- Open pages show a notice if the server stops, and reconnect when it is started again.
- App launcher: the `.deb` and per-user install add a **qbible** entry with an icon to the
  Ubuntu app drawer (`qbible.desktop`, hicolor icons 16–512 px and SVG). Launching opens the
  browser interface and the server stops when its pages close. Launching again while it is
  running reuses the running server, and a launcher-started server stops after a minute if no
  page connects.
- New app icon (also used as the browser favicon).
- Fixed a harmless "BrokenPipeError" message from `qbible --version | head -0` and similar.

## 1.1.0 — 2026-10-13

- Browser: translation picker, shown when more than one translation is installed. Switching
  keeps the current passage or search. Passages or books missing from the chosen translation
  are reported with links to translations that have them. The choice is remembered per browser.
  Bookmarks and history from other translations are labelled with their abbreviation.
- Search URLs carry the translation (`/search?q=…&t=ID`) when it isn't the default.

## 1.0.0 — 2026-10-13

First release.

- Complete King James Version (66 books, 1,189 chapters, 31,102 verses) from eBible.org /
  CrossWire, validated against an independent versification table.
- `qbible` CLI: read, chapter, next/previous (stored reading position), random, books,
  search (words, phrases, exclusions, prefixes, pagination, context, JSON), ref, bookmarks,
  history, interactive shell, translations, import/remove-translation, validate, config,
  paths, bash completion.
- Browser interface (`qbible serve`): book/chapter/verse selectors, direct reference entry,
  stable URLs, search with highlighting and reference detection, font size/family, line
  spacing, layout, light/dark/system themes, bookmarks with labels, reading history,
  copy with reference, keyboard support, responsive layout, print stylesheet.
- Loopback-only local server with CSP, CSRF and DNS-rebinding defences.
- Debian package and per-user installer.

Not included: Android app, service worker/PWA, a translation picker in the browser,
curated cross-references.

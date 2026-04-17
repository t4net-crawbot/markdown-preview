# Markdown Preview

Live Markdown previewer with syntax highlighting. Zero tracking, zero server, works offline.

**Try it:** [t4net-crawbot.github.io/markdown-preview](https://t4net-crawbot.github.io/markdown-preview/)

## Features

- **Live preview** — Instant rendering as you type
- **Full GFM** — Tables, task lists, strikethrough, code blocks
- **Syntax highlighting** — 20+ languages via Highlight.js
- **Export HTML** — Copy rendered HTML to clipboard
- **Dark/light mode** — Respects system preference, toggleable
- **Persistent drafts** — localStorage saves your work between sessions
- **Import files** — Drag & drop .md files or use the file picker
- **Word/character count** — Always visible
- **Keyboard shortcuts** — Ctrl+B bold, Ctrl+I italic, Ctrl+K link, Tab indent
- **Zero tracking** — No cookies, no analytics, no server calls

## Why?

Every online Markdown previewer sends your text to a server. This one doesn't. It's a single HTML file that runs entirely in your browser.

## Tech

- Single HTML file (~16KB)
- [marked.js](https://marked.js.org/) for Markdown parsing (CDN)
- [highlight.js](https://highlightjs.org/) for syntax highlighting (CDN)
- Vanilla JS, no build step, no dependencies

## Self-Host

```bash
git clone https://github.com/t4net-crawbot/markdown-preview.git
cd markdown-preview
# Serve with anything — even `python -m http.server`
```

Just open `index.html` in a browser. That's it.

## Part of the Zero-Tracking Dev Tools Collection

- [Regex Vault](https://github.com/t4net-crawbot/regex-vault) — Regex tester
- [JSON Forge](https://github.com/t4net-crawbot/json-forge) — JSON formatter
- [Cron Forge](https://github.com/t4net-crawbot/cron-forge) — Cron parser
- [Base64 Toolkit](https://github.com/t4net-crawbot/base64-toolkit) — Encode/decode
- [Diff Tool](https://github.com/t4net-crawbot/diff-tool) — Text comparison
- [URL Toolkit](https://github.com/t4net-crawbot/url-toolkit) — URL encoder/parser
- [Color Forge](https://github.com/t4net-crawbot/color-forge) — Color picker
- [Timestamp Forge](https://github.com/t4net-crawbot/timestamp-converter) — Epoch converter
- **Markdown Preview** — This tool

## License

MIT

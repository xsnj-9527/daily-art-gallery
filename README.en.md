<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="Daily Gallery Logo" />
</p>

<h1 align="center">Daily Gallery</h1>

<p align="center">A daily rotating gallery of 30 public-domain museum artworks providing a warm dark editorial theme, adjustable chat wallpaper, and an interactive gallery panel for both <strong>DeepSeek Harness (DSH)</strong> and <strong>Antigravity</strong>.</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./antigravity/README.md">Antigravity Guide</a> · <a href="./assets/catalog.json">Artwork Catalog</a>
</p>

## Overview

Bundles **30 curated landscape museum works** from Wikimedia Commons (Public Domain) and the Cleveland Museum of Art Open Access collection (CC0), rotating daily for a full month with per-artwork WCAG AA dark charcoal palettes.

| Edition | Location | Highlights |
|---|---|---|
| **DeepSeek Harness (DSH)** | Repo root | Frame-0 wallpaper injection via `webserver/index-inject` (zero flash on restart), `state.json` single source of truth immune to async host theme adoption, Home Fade / Chat Veil / Full Painting previews, live **Chat Opacity** slider, automatic zh/en localization via `ctx.locale`, midnight auto-rotation, and the `daily_gallery` agent tool. Zero build step, zero runtime npm deps. |
| **Antigravity** | [`./antigravity/`](./antigravity/) | Dynamic theme slot (`themes/daily-gallery.json`), sidebar MCP App gallery with **Home Fade / Full Painting** toggle and live **Chat Opacity** slider, plus an optional zero-token Windows scheduled task script (`rotate.ps1`). |

> Git automatically deduplicates identical image blobs across both directories, so cloning the entire repository downloads only ~**22 MB**.

## Compatibility

- **DSH**: Web and Desktop (verified on DSH CLI `0.1.1-rc.2` and DSH Desktop `0.3.0-rc.4`; `dsh.engines.dsh: ">=0.1.1-rc.1"`), Node.js `>= 20`.
- **Antigravity**: Desktop app with plugin themes and MCP Apps; the optional `rotate.ps1` scheduler targets Windows PowerShell `5.1` / `7+`.

## Install / Uninstall

### DeepSeek Harness (DSH)

```sh
# Install directly from GitHub (recommended)
dsh plugin --profile desktop add github:xsnj-9527/daily-art-gallery

# Or clone and install locally
git clone https://github.com/xsnj-9527/daily-art-gallery.git
dsh plugin --profile desktop add ./daily-art-gallery

# Web profile
dsh plugin --profile web add github:xsnj-9527/daily-art-gallery

# Uninstall
dsh plugin --profile desktop remove dsh-daily-art-gallery
```

Refresh or restart DSH Desktop after installation (remove any older combined `daily-art-gallery` package first to avoid collisions). The `files` allowlist excludes `antigravity/` when packing the DSH npm tarball.

### Antigravity

Clone the repository and copy [`./antigravity/`](./antigravity/) into `~/.gemini/config/plugins/daily-art-gallery`, then choose **Daily Gallery** under **Settings → Appearance → Preset** and click Apply. See [antigravity/README.md](./antigravity/README.md) for optional Windows daily rotation setup.

## Quick start

- **DSH**: Open **Daily Gallery** from the left sidebar to switch preview modes, drag **Chat Opacity** (0% stops rendering the chat background image), filter by genre, or browse with `← / →`. You can also ask your assistant: `"Show today's Daily Gallery painting"`, `"Next painting"`, or `"Set chat wallpaper opacity to 0.3"`.
- **Antigravity**: Open **Daily Gallery** from the sidebar MCP App to switch artworks or adjust `Chat Opacity`, or run `scripts/rotate.ps1 -Next` / `-Prev` / `-Reset`.

## Configuration

- **DSH** requires no `cordis.patch.yml` edits. Runtime state persists at `$DSH_HOME/dsh-daily-art-gallery/state.json`:

| Field | Default | Description |
|---|---|---|
| `offset` | `0` | Manual artwork offset (`0` = automatic daily rotation, epoch `2026-12-20` = #01 *The Starry Night*) |
| `chatOpacity` | `0.4` | Active chat wallpaper opacity (`0` to `1`, `0` disables the chat image) |
| `themeEnabled` | `true` | Whether Daily Gallery's dark theme and wallpaper are active |

- **Antigravity** stores state at `~/.gemini/config/plugins/daily-art-gallery/assets/state.json`; see [antigravity/README.md](./antigravity/README.md).

## Permissions & data

- **Offline-first**: All 30 artworks, thumbnails, and palettes live locally in `assets/` with zero outbound network calls at runtime.
- **DSH HTTP boundaries**: `/plugins/dsh-daily-art-gallery` accepts loopback `Host` headers only, blocks `sec-fetch-site: cross-site` and non-loopback `Origin`, enforces `Content-Type: application/json` on POST routes, and strictly validates artwork slugs against path traversal.
- **Tool scope**: `daily_gallery` only reads/writes its own `state.json` and broadcasts UI state.

## Troubleshooting

- **Host theme appears after restart (DSH)**: Make sure the theme isn't paused in the Daily Gallery panel and no older `daily-art-gallery` bundle is active.
- **No chat wallpaper (DSH)**: Verify **Chat Opacity** is above `0%`. If a future DSH build changes `data-phase="hero" / "active" / "settling"` or `[data-composer-seat]`, update the selectors in `lib/gallery.js` and `client/client.js`.
- **Confirm bundle layer (DSH)**: Run `dsh --profile <name> --dump-config` and check for `# == dsh-daily-art-gallery`.

## Development

```sh
# DSH edition (zero build step)
npm run check
npm test

# Antigravity edition (MCP App rebuild)
cd antigravity && npm install && npm run build
```

## License & security

- **Code**: MIT License, see [LICENSE](./LICENSE).
- **Artworks**: All 30 museum works are Wikimedia Commons Public Domain scans or Cleveland Museum of Art Open Access (CC0), credited per piece in [assets/catalog.json](./assets/catalog.json).
- **Security**: No secrets, no telemetry, no outbound requests. Report issues at [GitHub Issues](https://github.com/xsnj-9527/daily-art-gallery/issues).

<!-- PROJECT LOGO -->
<br />
<p align="center">
  <a href="https://github.com/brennanbrown/foothills">
    <img src="favicon/android-chrome-512x512.png" alt="Foothills Logo" width="120" height="120">
  </a>

  <h3 align="center">Foothills — Tumblr Theme for Poetry & Community</h3>

  <p align="center">
    A warm, accessible Tumblr theme for writers and community builders.
    <br />
    <a href="docs/GUIDE.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <strong><a href="https://foothills-tumblr.netlify.app/preview/">View Demo</a></strong>
    ·
    <a href="https://github.com/brennanbrown/foothills/issues">Report Bug</a>
    ·
    <a href="https://github.com/brennanbrown/foothills/issues">Request Feature</a>
  </p>
</p>

<!-- BADGES -->
<p align="center">
  <a href="https://app.netlify.com/start/deploy?repository=https://github.com/brennanbrown/foothills"><img alt="Deploy to Netlify" src="https://www.netlify.com/img/deploy/button.svg"></a>
</p>
<p align="center">
<img alt="GitHub code size in bytes" src="https://img.shields.io/github/languages/code-size/brennanbrown/foothills"> 
<img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/brennanbrown/foothills"> 
<a href="https://github.com/brennanbrown/foothills/search?l=css"><img alt="Top language" src="https://img.shields.io/github/languages/top/brennanbrown/foothills"></a>
<a href="https://github.com/brennanbrown/foothills/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/brennanbrown/foothills"></a> 
<a href="https://github.com/brennanbrown/foothills/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/brennanbrown/foothills"></a>
<a href="https://github.com/brennanbrown/foothills/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/brennanbrown/foothills"></a> 
<br />
<a href="https://github.com/brennanbrown?tab=followers"><img alt="Followers" src="https://img.shields.io/github/followers/brennanbrown?label=Follow%20Me%21&style=social"></a>
<a href="https://github.com/brennanbrown/foothills/watchers"><img alt="Watchers" src="https://img.shields.io/github/watchers/brennanbrown/foothills?label=Watch%21&style=social"></a>
<a href="https://github.com/brennanbrown/foothills/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/brennanbrown/foothills?label=Star%21&style=social"> </a>
<a href="https://github.com/brennanbrown/foothills/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/brennanbrown/foothills?label=Fork%21&style=social"></a>
</p>

![Foothills screenshot](docs/screenshot.png)

This repo contains:
- `theme/foothills.html` — the complete single‑file Tumblr theme for Tumblr’s Custom HTML editor.
- `assets/foothills.css` — the theme’s stylesheet (required for full styling), hosted externally and referenced in Theme Options.
- `preview/` — static demo page mirroring the theme, served via Netlify.
- `docs/` — documentation (`GUIDE.md` plus reference copies of Tumblr’s theme docs and guidelines).
- Optional demo hosting via Netlify.

## Features

- Theme palette system (Prairie, River, Night, Burnt) with one‑click cycling and persistence
- SEO in head: canonical, Open Graph, Twitter Cards, theme‑color, optional JSON‑LD structured data
- Pinned post styling with accent top bar and `pinned-badge`
- First‑class reblog trail support for every post type — NPF and legacy (photo, panorama, photoset, quote, link, chat, audio, video)
- Native + embedded audio (Spotify/Soundcloud) player support; keep‑reading links for truncated posts
- Poetry formatting for originals and via tag detection (#poetry/#poem)
- Sidebar widgets: About (with “Currently Reading”), Social grid, Substack, Blogroll, Featured Tags, Community CTA, Donate
- Localized UI strings via Tumblr `{lang:...}` keys wherever valid keys exist
- Accessibility basics: skip link, landmarks, keyboard‑friendly overlays, ISO datetimes

## Quick Start

1) Open Tumblr → Customize → Edit HTML.
2) Paste the entire contents of `theme/foothills.html`.
3) Save and exit HTML editor.
4) In Customize → Theme Options, set:
   - Colors, fonts, palette
   - Nav links, Social URLs (full URLs), Calendly link
   - Toggles (poetry formatting, hero CTA, Use Chota CSS, Donate)
   - `External Stylesheet URL` to your hosted `assets/foothills.css` — required for full styling; only a bare readability fallback is inlined

## External Stylesheet Options

There are two supported ways to host `assets/foothills.css`:

- GitHub Raw (good for development and personal use)
  - Example URL: `https://raw.githubusercontent.com/brennanbrown/foothills/MAIN_OR_TAG/assets/foothills.css`
  - Replace `MAIN_OR_TAG` with your default branch (e.g., `main`) or a version tag.

- Tumblr Static Assets (required for Theme Garden submission)
  - In Customize → Theme → Theme Assets (Upload), upload `foothills.css`.
  - Copy the uploaded file URL and paste into the `External Stylesheet URL` theme option.

Note: Tumblr Theme Submission Guidelines require hosting assets on Tumblr's static uploader for themes listed in the Theme Garden. For your own blog, GitHub Raw is fine, but Tumblr may cache differently.

## Theme Options (Customizer)

- Colors: `Accent Color`, `Link Color`, `Background`, `Text`
- Fonts: `Poetry Font`, `Headers Font`, `Body Font`, `UI Font`
- Palette: `Color Palette` (Prairie, River, Night, Burnt)
- Toggles:
  - `Show Calendly CTA`
  - `Show Current Reading`
  - `Enable Poetry Special Formatting`
  - `Use Chota CSS` (loads pinned `https://unpkg.com/chota@0.9.2`)
  - `Show Donate`
  - `Enable Structured Data` (adds a simple JSON-LD Blog schema)
- Text fields:
  - `Calendly Link`
  - `Substack Embed Code` (paste iframe/embed)
  - `Email Address`
  - `Current Reading`
  - Social URLs (full): `Instagram URL`, `Bluesky URL`, `Goodreads URL`, `Twitter URL`, `AO3 URL`, `Mastodon URL`
  - `Instagram Handle` (fallback if Instagram URL not set)
  - `External Stylesheet URL`
  - Blogroll entries (x5)
- Everything user-facing is customizable — labels (`Reblog Label`, `Like Label`,
  `Palette Toggle Label`, `Read More Label`, `Asked Label`, section titles),
  icons (`Nav Link 1–5 Icon`, `Ask Icon`, `Submit Icon`, `Random Icon`, `Archive Icon`,
  plus the social icons), and the `Poetry Tags` list driving poetry formatting.
  The footer attribution line can be hidden with `Show Theme Credit`.
  See `docs/GUIDE.md` for the full reference.

### SEO Options
- `SEO Title Override`
- `SEO Description Override`
- `OG Image URL` (preferably 1200×630)
- `Twitter Username` (without @)
- `Canonical URL`
- `Enable Structured Data` (adds a simple JSON-LD Blog schema)

## Structure

- Header with nav: About, Books, Contact, Ask, Submit, Random, Archive (icons)
- Optional hero on index with CTA (Calendly)
- Main content with full reblog trail support for NPF and legacy post types
- Sidebar widgets: About, Social (2‑per‑row links), Substack, Blogroll, Featured Tags, Write Club, Donate
- Pagination with jump pages
- Accessibility basics: skip link, focus styles, semantic landmarks

## Poetry Formatting

If `Enable Poetry Special Formatting` is on, `.post-body` for original text posts applies `.poetry-formatting` styles. Additionally, any post tagged `#poetry` or `#poem` gets the class via a small script, improving display on reblogs too.

## Pinned Posts

Pinned posts receive a subtle highlight so an intro post stands out:

- Adds `pinned-post` class with an accent top bar
- Renders a small `pinned-badge` chip with a thumbtack and `{PinnedPostLabel}`

## Mobile Layout & Hover Improvements

- On small screens the header nav stacks in centered rows beneath the blog title — no hamburger drawer, all links stay visible
- The sidebar follows the posts on mobile instead of being hidden
- Hover background uses a unified `--hover` token across light/dark palettes

## Live Demo

View the theme demo on Netlify:

- https://foothills-tumblr.netlify.app/preview/

Netlify builds serve the `/preview/` page and load `../assets/foothills.css` directly from the repo.

## Documentation & Changes

- Full guide: [`docs/GUIDE.md`](docs/GUIDE.md)
- Changelog: [`CHANGELOG.md`](CHANGELOG.md)

## Development Notes

- CSS variables are set inline in the HTML `<style>` block, exposing theme option values to the external CSS: `--bg`, `--text`, `--accent`, `--link`, `--font-poetry`, `--font-headers`, `--font-body`, `--font-ui`.
- `assets/foothills.css` is the single source of truth for layout, palettes, and components — do not duplicate those rules into the inline `<style>` block, which follows the external stylesheet in source order and would silently override it.
- If you prefer a micro framework, toggle `Use Chota CSS` in options.
- For Theme Garden submission, ensure all assets (CSS, images) are uploaded via Tumblr Theme Assets and URLs updated in options. Replace Font Awesome CDN with Tumblr‑hosted SVGs.

## License

See `LICENSE` in the repository.

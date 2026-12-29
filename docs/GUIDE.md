# Foothills Theme Guide

This document expands on the Quick Start note in `theme/foothills.html`. It explains installation, options, and customization.

## 1) Install

- Tumblr → Customize → Edit HTML → Paste the contents of `theme/foothills.html` → Save.
- Host `assets/foothills.css` and set the Theme Option `External Stylesheet URL`.
  - Personal blog: a GitHub raw URL is fine for testing.
  - Theme Garden: upload CSS to Tumblr Theme Assets (HTTPS) and use that URL.
- **The external stylesheet is required for full styling.** Only a bare readability
  fallback (background, text, link colors) is inlined in the theme file. All layout,
  palette, and component CSS lives in `assets/foothills.css` as the single source of
  truth — do not copy those rules into the inline `<style>` block. Because the inline
  block follows the external stylesheet in source order, duplicates there silently
  override it and drift out of sync (this happened once; see the audit notes in
  `CHANGELOG.md`).

## 2) Theme Options

- Colors: `Background`, `Text`, `Accent`, `Link`.
- Fonts: `Poetry Font`, `Headers Font`, `Body Font`, `UI Font`.
- Toggles:
  - `Show Calendly CTA`
  - `Show Current Reading`
  - `Enable Poetry Special Formatting`
  - `Use Chota CSS`
  - `Show Donate`
  - `Show Theme Credit` (footer attribution line)
  - `Enable Structured Data` (JSON-LD `Blog` schema)
- SEO:
  - `SEO Title Override`, `SEO Description Override`
  - `OG Image URL` (1200×630 recommended)
  - `Twitter Username` (without @)
  - `Canonical URL`
- Favicons (optional; leave blank to rely on Tumblr `{Favicon}`):
  - `Apple Touch Icon URL`
  - `Favicon 32 URL`
  - `Favicon 16 URL`
  - `Webmanifest URL`
- Text fields:
  - `Email Address`
  - `Current Reading`
  - `Footer SEO Blurb`
  - Social URLs (full URLs): `Instagram URL`, `Bluesky URL`, `Goodreads URL`, `Twitter URL`, `AO3 URL`, `Mastodon URL`
    - If `Instagram URL` isn’t set, the theme falls back to `Instagram Handle`.
    - The Mastodon link carries `rel="me"`, which Mastodon uses for profile-link
      verification (the green checkmark when your profile links back to the blog).
  - Action labels: `Reblog Label`, `Like Label`, `Palette Toggle Label`
    (these have no Tumblr-localized string, so they’re customizable text options)
  - Post labels: `Read More Label`, `Asked Label`, `Featured Tags Section Title`,
    `Currently Reading Label`
  - `Poetry Tags` — comma-separated tag list (default `poetry,poem`) that triggers
    poetry formatting when `Enable Poetry Special Formatting` is on. Matching is
    case-insensitive and the `#` prefix is optional.
- Header links: `Nav Link 1–5 Label/URL/Icon` — icons are Font Awesome classes,
  so a custom link’s icon can match its destination.
  - System-link icons are also configurable: `Ask Icon`, `Submit Icon`,
    `Random Icon`, `Archive Icon`.
- Blogroll links (x5): `Blogroll Link {N} URL/Title/Description`

### A note on option names

Keep theme option names free of punctuation. Tumblr converts option names into
template variables by stripping spaces (e.g. `if:Show Calendly CTA` →
`{block:IfShowCalendlyCTA}`), and variable names are alphanumeric — a hyphenated
option like `Enable SEO JSON-LD` has no reliably parseable block form. This is why
the JSON-LD toggle is named `Enable Structured Data`.

## 3) Palettes

- Select `Color Palette` (Prairie, River, Night, Burnt) in the editor.
- The palette button in the header cycles palettes and saves the choice in localStorage.
- Palette definitions live only in `assets/foothills.css`. The customizer colors
  (`Background`, `Text`, etc.) seed the `:root` tokens; the active palette overrides
  them via `body[data-palette]`. If you want customizer colors to win, remove or
  adjust the palette blocks in the CSS.

## 4) Mobile Layout

- On small screens the sticky header becomes static and the nav stacks in centered
  rows beneath the blog title — there is no hamburger drawer (one existed early in
  development and was deliberately removed in favour of always-visible links).
- The sidebar follows the posts rather than being hidden, so mobile readers still
  see About, Connect, Blogroll, and other widgets.

## 5) Posts

- Dates: exact format, e.g., `Monday, January 1st, 2025 at 12:59PM`, linking to the permalink,
  with a machine-readable ISO `datetime` attribute.
- Posts truncated with a Read More break show a permalink link on index pages,
  labelled with the customizable `Read More Label` option.
- Reblog trails render — with usernames — for **every** post type: text/NPF, answer,
  photo, panorama, photoset, quote, link, chat, audio, and video.
- Audio posts support both Tumblr-native audio (`{AudioPlayer}`) and external embeds
  such as Spotify/Soundcloud (`{AudioEmbed-500}`).
- Reblog/Like actions:
  - Reblog uses a Font Awesome retweet icon linking to `{ReblogURL}`.
  - Like overlays a Font Awesome heart on Tumblr’s `{LikeButton}` iframe for visuals while keeping functionality.
- Quote styling is scoped to quote posts and won’t affect other metadata.
- Pinned posts: an accent top bar and a `pinned-badge` chip with `{PinnedPostLabel}`
  (the documented block — there is no documented `{block:PinnedPost}`).
- `{block:Posts}` is invoked with `inlineMediaWidth="640"` and
  `inlineNestedMediaWidth="250"` so NPF inline media sizes match the layout.

## 6) Featured Tags / Donate

- Featured Tags render as a sidebar widget of chips when the blog has featured tags
  (`{block:HasFeaturedTags}` / `{block:FeaturedTags}`).
- Donate widget (Ko-fi by default): configured by `Show Donate`, `Donate URL`, `Donate Button Label`, `Donate Blurb`.
- CTA buttons include subtle hover/press animations; text color is fixed to white on all states.

## 7) Search

- The magnifying-glass button opens a full-screen overlay with the search input.
  ESC, clicking the backdrop, or ✕ closes it.
- On search result pages, the result count (`{lang:SearchResultCount results}`) and
  any no-results message render in a panel at the bottom of the page, above the footer.

## 8) Localization

- UI strings use Tumblr’s localized `{lang:...}` keys wherever valid keys exist
  (Search, Archive, Random, Close, Navigate, Tags, Notes, Related Posts, pagination,
  post-type nouns, etc.), so those strings follow the blog’s language setting.
- Only use keys from Tumblr’s official list — invalid keys (e.g. `{lang:Search results}`,
  `{lang:Change palette}`) render as empty strings. Labels without valid keys are
  customizable `text:` options instead.
- Reference: https://www.tumblr.com/docs/en/localizing_themes

## 9) Assets and Icons

- For Theme Garden, host CSS and images via Tumblr Theme Assets (HTTPS).
- Font Awesome 6.7.2 is loaded from cdnjs with an SRI integrity hash — this version
  includes the `fa-brands fa-bluesky` icon. For Theme Garden submission, replace the
  CDN with uploaded SVG sprites or a Tumblr-hosted copy of the icon set.
- Favicons: optional Theme Option URLs; Tumblr’s `{Favicon}` tag remains as fallback.

## 10) Local Preview

- Serve the repo root statically (e.g. `python3 -m http.server`) and open `preview/index.html`.
- The preview mirrors the theme’s structure, palette toggle (with the same localStorage key),
  and search overlay, using static sample content.
- External CSS not applying in preview: serve from repo root so `/assets/foothills.css` resolves correctly.

## 11) Dev Notes

- CSS relies on variables: `--bg`, `--text`, `--accent`, `--link`, and font tokens,
  plus derived `--surface`, `--surface-soft`, `--border`, and `--hover` tokens that
  adapt per palette. Reuse these — hardcoded `rgba(0,0,0,…)` tints are invisible on
  dark palettes.
- Keep new UI consistent by reusing the existing card and button patterns.
- If you add a theme option, use punctuation-free names (see §2) and declare every
  `text:` option you reference — undeclared options render as empty strings.

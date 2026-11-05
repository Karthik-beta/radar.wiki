# Brand assets

The reasons behind these assets are in [ADR 0004](https://github.com/Karthik-beta/radar/blob/main/docs/adr/0004-brand-assets.md). To change them, edit the sources in `design/brand/` and run `node scripts/build-assets.mjs`.

## The mark

![Radar mark](https://raw.githubusercontent.com/Karthik-beta/radar/main/public/icon-192.png)

Two radar rings around a centre dot, with one coral blip on the outer ring. The blip is the item waiting on you. It uses `--color-hot`, the colour an item turns after waiting longest.

At 16 to 48 px the favicon drops the inner ring and uses thicker strokes:

![Favicon](https://raw.githubusercontent.com/Karthik-beta/radar/main/public/icon.svg)

## Social preview

![Social preview](https://raw.githubusercontent.com/Karthik-beta/radar/main/design/brand/social-preview.png)

Upload `design/brand/social-preview.png` in the repository's **Settings**, under **Social preview**. GitHub has no API for it.

## Files

| File | Use |
| --- | --- |
| `public/favicon.ico` | Fallback browser icon, 16, 32 and 48 px |
| `public/icon.svg` | Browser tab icon |
| `public/apple-touch-icon.png` | iOS home screen, 180 px |
| `public/icon-192.png`, `public/icon-512.png` | Web app manifest |
| `public/icon-maskable-512.png` | Android adaptive icon |
| `public/manifest.webmanifest` | Add to home screen |
| `public/fonts/` | Schibsted Grotesk and Funnel Display, variable WOFF2, SIL Open Font License 1.1 |

## Fonts

Both fonts are served from Radar's own domain, never from Google Fonts. That keeps the Content Security Policy strict and stops page loads from reaching a third party.

| Font | Use | Source |
| --- | --- | --- |
| Schibsted Grotesk | All interface text | `@fontsource-variable/schibsted-grotesk` 5.3.0 |
| Funnel Display | The Your turn count and the wordmark | `@fontsource-variable/funnel-display` 5.3.0 |

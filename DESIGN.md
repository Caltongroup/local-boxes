---
name: Local Boxes — The Desk Catalog
description: A printed buyer's directory for deskside AI computers. Paper and ink, hairline rules, typographic specs. No dark-mode glow, no SaaS pills, no Inter.
colors:
  paper: "#f3f0e7"
  paper-deep: "#e8e4d8"
  ink: "#1a1915"
  text-muted: "#534e45"
  forest: "#14532d"
  forest-deep: "#0f3f22"
  rule: "#cfc9b8"
  rule-strong: "#1a1915"
  warn: "#8a4b00"
  bad: "#9b2c2c"
  on-paper-accent-bar: "#3f6b12"
typography:
  display:
    fontFamily: '"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Times New Roman", serif'
    fontWeight: 600
    lineHeight: 0.96
    letterSpacing: "-0.03em"
  body:
    fontFamily: '"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Times New Roman", serif'
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: 'ui-monospace, "SF Mono", "Cascadia Mono", Menlo, Consolas, monospace'
    fontSize: "12px"
    fontWeight: 500
    letterSpacing: "0.08em"
    textTransform: uppercase
  data:
    fontFamily: 'ui-monospace, "SF Mono", "Cascadia Mono", Menlo, Consolas, monospace'
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.35
    fontVariantNumeric: "tabular-nums"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  2xl: "64px"
rounded:
  none: "0px"
  hairline-box: "0px"
motion:
  feedback: 140ms
  easing: "ease"
---

# Design System: Local Boxes — The Desk Catalog

## Overview

**Creative North Star: "A printed dealer's catalog on the desk."**

Local Boxes is a slow buyer's guide, not a product launch. The screen should feel like a paper directory you can mark up: warm off-white stock, black ink, hairline rules, and typographic spec tables. Color is forest green for links and wayfinding, used like a printer's registration, not a glow.

This is a deliberate break from the previous charcoal-and-lime look, which read as a generic dark “AI tool” surface (radial wash, neon accent, gradient-filled cards). The type family stays — Palatino / Iowan is already the voice of the site — but it now sits on paper, at a catalog scale, with sharper hierarchy between display, body, and data.

**Key characteristics**

- Light paper, not a dark canvas. No gradients, no glow, no glass, no drop shadows.
- Two type roles only: a serif for words, a system monospace for navigation, metadata, and figures.
- Cards are catalog entries, ruled off, not nested panels. No pills, no rounded app chrome.
- Forest green for links and “you are here.” The old chartreuse (`#c4f06a`) is retired as text: it fails contrast on paper.
- Motion is almost none. Links and rules may settle in 140ms. `prefers-reduced-motion` turns that off.

## Colors

```yaml
colors:
  paper: "#f3f0e7"          # page stock
  paper-deep: "#e8e4d8"     # recessed wells (notes, frames)
  ink: "#1a1915"            # body and display
  text-muted: "#534e45"     # secondary copy (7.2:1 on paper)
  forest: "#14532d"         # links, kickers, here-state (8.0:1)
  forest-deep: "#0f3f22"    # link hover
  rule: "#cfc9b8"           # hairlines
  rule-strong: "#1a1915"    # masthead and section rules
  warn: "#8a4b00"           # caution (5.97:1)
  bad: "#9b2c2c"            # error (6.60:1)
  on-paper-accent-bar: "#3f6b12"  # featured left rule only, not small text
```

All body, UI, and link colors meet WCAG 2.2 AA against `paper` (4.5:1 normal text, 3:1 large and UI). Do not use the retired lime as type or as an icon on paper.

## Typography

Display and body share one serif stack: `"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Times New Roman", serif`. No webfonts, no CDNs, no Inter. Fallbacks are metric-adjacent system serifs.

- **Display (home hero, page titles):** 600 weight, tight leading (~0.96), slight negative tracking, scale `clamp(40px, 6.4vw, 72px)` on the homepage hero and `clamp(32px, 5vw, 48px)` on listing titles.
- **Body:** 18px / 1.5, measure capped at ~42em (about 60–70 characters). Listing ledes stay 18–20px.
- **Labels and data:** system ui-monospace with tabular numerals. 12px tracked uppercase for kickers, nav, section labels; 13px for stat values and compare tables.
- Hierarchy is size + weight + ink vs muted — not color rainbows.

## Elevation & depth

There is no elevation system. The page is flat stock. A “raised” or “recessed” feeling comes only from a hairline rule or a one-step shift to `paper-deep` behind media, notes, and buy boxes. No shadows, no blurs, no gradient fills.

## Shapes

Corners are square. The previous 2px radius and circular clip badge are gone. A badge is a hairline rectangle. The play-clip marker is a square.

## Layout

A single column, max 1040px, generous side margins. The masthead is a catalog head: wordmark and nav on one baseline, closed by a double rule. Section labels sit above a full-width hairline. Homepage cards stack as a tight list of entries (one column on a phone, still a single readable column on a desktop — a directory, not a dashboard). Hub doors are typographic blocks with a top rule, not tiles that look like cards inside cards.

Listing pages keep the existing order: kicker, title, lede, still, stats, prose, buy box. Stats remain a definition list with a hairline over each cell. The 16:9 ad and stills keep their frames; only the frame color changes to a paper-deep well with a hairline.

At 375px: 16px side padding, hubs and media go full width, card media (when present) becomes 16:9, nav wraps, no horizontal scroll.

## Components

- **Header / wordmark:** monospace, uppercase, ink. The `/ section` suffix is muted. No accent wash behind it.
- **Nav:** monospace labels, muted until hover or `.here`, which is forest with a 1px underline rule. Not pills.
- **Catalog entry (`.card`):** transparent, top hairline, no fill, no radius. Featured entries get a 3px forest-left bar only.
- **Stats:** monospace grid; labels muted, values ink, tabular numbers.
- **Verdict:** 3px forest left rule, ink text.
- **Hubs / start-here doors:** top rule, no fill, forest strong line, muted span.
- **Notes, buy-from, transcript:** paper-deep well, hairline, not a second card skin.
- **Photo / video frames:** hairline, paper-deep, square corners, captions in muted 13px.
- **Footer:** double-rule top, muted 14px serif, forest links.
- **Focus:** `2px solid forest` outline, 2px offset, on every interactive control including `video`.

## Motion

```yaml
motion:
  feedback: 140ms
  easing: ease
```

Only color and underline-offset may ease. Nothing bounces, fades in on load, or moves layout. Under `prefers-reduced-motion: reduce`, transitions are `none`.

## Do's and Don'ts

**Do**

- Keep every listing, price, photo, caption, credit, alt text, link, and the GB10 ad intact.
- Let type and rules do the work.
- Check contrast if you retint paper or ink.
- Test 375px and a 1440px desktop before calling it done.

**Don't**

- Don't introduce purple or blue gradients, Inter, pill buttons, or cards nested in cards.
- Don't load fonts or CSS from a CDN.
- Don't use the old chartreuse as text or icons on paper.
- Don't add “Photo coming soon” slots, empty gray boxes, or GIGABYTE / MSI EdgeXpert homepage cards.
- Don't copy Impeccable’s gold-and-paper jewelry, Hallmark theme packs, or any Holodeck brand cues. This is Local Boxes only.

## Accessibility

- Body, muted, links, warn, and bad all meet AA against paper.
- Visible `:focus-visible` on links, buttons, and media controls.
- `overflow-x: clip` on the root to prevent stray horizontal scroll; images and video stay `max-width: 100%` with a 16/9 aspect on the ad.
- Captions and credits remain in the DOM; color is never the only signal.

## Where it lives

Tokens and rules live in `styles.css` (`:root` and the existing class hooks). HTML is unchanged in this refresh: content, card count, sitemap, and media files stay as they are. This file is the written system for the preview branch.

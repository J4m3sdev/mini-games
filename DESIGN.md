# DESIGN.md: Apple.com

## Source
- URL: https://www.apple.com
- Capture date: 2026-06-22
- Evidence: Firecrawl `branding` + `images` scrape (`.firecrawl/apple-branding.json`), full-page screenshot (`.firecrawl/apple-screenshot.png`), page markdown (`.firecrawl/apple-page.md`)

## Reference Screenshot
![Full-page screenshot of Apple.com](./.firecrawl/apple-screenshot.png)

Use this screenshot as the visual source of truth for layout, hierarchy, density, and feel. Tokens below describe the same page in machine-readable form.

## Design Summary
Apple's homepage is a vertical stack of full-bleed "tiles," each a self-contained promo: a centered headline, a short tagline, one or two blue chevron links, and a single product image on a flat background. Tiles alternate between white and very light gray (and occasionally full black). The system is defined by **extreme whitespace, a near-invisible neutral palette, one confident blue accent, large semibold typography, and pill-shaped controls.** It feels calm, premium, and product-first. Recreating it means: get the spacing and type scale right, keep color almost entirely grayscale, and let a single blue do all the interactive work.

## Design Tokens

### Colors
| Role | Hex | Notes |
|------|-----|-------|
| Page background | `#ffffff` | Default tile background |
| Section background (alt) | `#f5f5f7` | Light gray tiles, the signature Apple gray |
| Dark tile / footer chrome | `#000000` / `#161617` | Black hero tiles + footer base |
| Text primary | `#1d1d1f` | Near-black, never pure `#000` for body copy |
| Text secondary | `#6e6e73` | Taglines, footnotes, footer links |
| Accent / link (on light) | `#0066cc` | Chevron text links |
| Accent / link (on dark) | `#2997ff` | Same links on black tiles *(branding scrape: `secondary #2997FF`)* |
| Primary button fill | `#0071e3` | Hover `#0077ed` *(branding scrape confirmed `#0071E3`)* |
| Hairline / border | `#d2d2d7` | Dividers, input borders (inferred) |

> The raw branding scrape reported `textPrimary: #999999`, which is the muted gray of the dark nav text, not body copy. Corrected to Apple's canonical `#1d1d1f` from the screenshot. Blue, button, and gray values are taken directly from the scrape.

### Typography
- **Font stack:** `"SF Pro Display","SF Pro Text",-apple-system,BlinkMacSystemFont,"Helvetica Neue",Helvetica,Arial,sans-serif` *(branding scrape: SF Pro Display = heading, SF Pro Text = body, with Helvetica Neue/Arial fallbacks)*
- **Type scale (inferred from screenshot):**
  - Hero headline: 48–56px, weight 600, letter-spacing −0.005em
  - Tile headline: 40px, weight 600
  - Tagline / subhead: 21–28px, weight 400, secondary color
  - Body: 17px, weight 400, line-height 1.47
  - Chevron link: 17–21px, weight 400, accent color
  - Footnote: 12px, weight 400, secondary color
- **Rules:** Headlines are semibold and tight; body is regular and airy. Almost everything is centered within a tile.

### Spacing And Layout
- **Base unit:** 4px *(branding scrape)*; spacing scale 8 / 16 / 22 / 40 / 80px
- **Max content width:** ~980px centered (1024px gutter container)
- **Tile rhythm:** large vertical padding (~50–80px) per tile; tiles butt directly against each other
- **Grid:** product tiles run full width, then split into a 2-column grid on desktop, 1 column on mobile; a denser "bento" grid appears in the entertainment section
- **Radius:** pill buttons `980px`; cards/tiles `18px` (inferred); inputs `12px`
- **Shadow:** essentially none on Apple's flat tiles; subtle `0 4px 24px rgba(0,0,0,.08)` is an acceptable inferred card lift
- **Border:** `1px solid #d2d2d7` hairlines

## Components
- **Nav:** fixed top bar, ~44px tall, translucent black (`rgba(0,0,0,.8)` + `backdrop-filter: blur(20px)`), small evenly-spaced links, centered logo glyph.
- **Pill button (primary):** fill `#0071e3`, text white, radius `980px`, padding ~`12px 22px`, no border, no shadow; hover lightens to `#0077ed`.
- **Pill button (secondary):** transparent fill, `1px` blue border, blue text, same radius.
- **Chevron text link:** accent color, no underline, trailing `›` ("Learn more ›", "Buy ›"); underlines on hover.
- **Promo tile:** centered headline + tagline + link row + product image on flat white or `#f5f5f7`.
- **Footer:** `#f5f5f7`, tiny `12px` secondary-gray link columns, hairline dividers, legal microcopy.

## Page Patterns
- Vertical stack of alternating light/dark full-bleed tiles.
- Each tile: headline → tagline → link row → image, all centered.
- Two-up tile grid below the heroes; collapses to one column on mobile.
- Dense bento grid for a secondary "endless entertainment" section.
- Sticky translucent nav; long multi-column footer with legal fine print.

## Content Style
- **Voice:** confident, minimal, benefit-led. Short noun-phrase headlines ("Apple for College").
- **CTAs:** always "Learn more ›" and "Buy ›" pairs; verb-first, low-pressure.
- **Density:** very low — one idea per tile, lots of air.

## Agent Build Instructions
To build a new site in this style:
1. Set `--bg:#fff; --bg-alt:#f5f5f7; --ink:#1d1d1f; --ink-2:#6e6e73; --blue:#0066cc; --blue-btn:#0071e3;` as CSS variables and the SF font stack on `body`.
2. Build a fixed translucent-black nav (~44px, blurred) with small centered links.
3. Lay out content as a vertical stack of centered tiles, alternating `--bg` and `--bg-alt`, generous vertical padding.
4. Each tile: semibold ~40–48px headline, ~24px regular secondary tagline, a row of blue chevron links and/or pill buttons, then imagery.
5. Use pill buttons (`border-radius:980px`) and chevron text links for all actions; keep one blue as the only saturated color.
6. Drop into a 2-column grid for repeated cards; 1 column under ~734px.
7. Close with a `#f5f5f7` footer of small gray link columns and legal microcopy.
8. Keep shadows minimal, corners rounded, motion subtle (200–400ms ease, gentle hover scale).

## Rerun Inputs
workflow: firecrawl-website-design-clone
source_url: https://www.apple.com
target_stack: static HTML/CSS/JS
output: DESIGN.md

# Huanze Brand System

Apply this brand layer to every output from the skill. Preserve Guizang's content architecture, grid, layout recipe, type hierarchy, and compression rules; change only the palette and brand mark.

## Source Logo

- File: `../assets/huanze-logo.png`
- Native size: `89 x 89px`
- Transparent background
- The artwork contains the orange-gold symbol, Chinese name, and `HUAN ZE` wordmark.

Never recolor, crop, rotate, stretch, redraw, outline, or add effects to the logo.

## Palette

| Role | Color | Usage |
|-|-|-|
| Huanze Orange | `#F47D21` | Primary accent, rules, key numbers, selected modules |
| Huanze Gold | `#FEC230` | Secondary highlight, limited to one or two functional areas |
| Ink | `#151515` | Main text, primary lines, dark fills |
| Steel Grey | `#9E9FA3` | Metadata, secondary labels, non-critical lines |
| White | `#FFFFFF` | Default clean background and logo-safe backing |
| Paper White | `#FAFAF8` | Optional Guizang paper background |

Use Huanze Orange as the single main accent. Huanze Gold is secondary and should stay below roughly 15% of the visible composition. Do not use gold for small text on white. Do not introduce unrelated red, green, blue, or purple accents.

Suggested tokens:

```css
:root {
  --paper: #FAFAF8;
  --paper-2: #FFFFFF;
  --ink: #151515;
  --grey-2: #D9D9D7;
  --grey-3: #9E9FA3;
  --accent: #F47D21;
  --accent-secondary: #FEC230;
  --accent-on: #151515;
}
```

## Logo Placement

Every output board must contain the logo in the top-right corner.

| Board | Logo image | Top | Right | Clear space |
|-|-|-|-|-|
| XHS 1080 x 1440 | `89 x 89px` | `72px` | `72px` | `24px` |
| Square 1080 x 1080 | `84 x 84px` | `64px` | `64px` | `24px` |
| Wide 2100 x 900 | `96 x 96px` | `56px` | `80px` | `28px` |

Insert the logo as the first or last direct child of every `.poster` / `.cover`, above decorative layers and below no content:

```html
<div class="huanze-brand" aria-label="焕泽信息">
  <img src="./assets/huanze-logo.png" alt="焕泽信息">
</div>
```

Use stable dimensions and a high z-index:

```css
.huanze-brand {
  position: absolute;
  top: 48px;
  right: 48px;
  width: 137px;
  height: 137px;
  padding: 24px;
  z-index: 20;
  display: grid;
  place-items: center;
  background: transparent;
}
.huanze-brand img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}
```

The XHS wrapper reserves the full `24px` clear space. Its inner image remains exactly `89 x 89px`, visually positioned `72px` from the top and right edges. For the other board sizes:

```css
.poster.square .huanze-brand {
  top: 40px;
  right: 40px;
  width: 132px;
  height: 132px;
  padding: 24px;
}
.poster.wide .huanze-brand {
  top: 28px;
  right: 52px;
  width: 152px;
  height: 152px;
  padding: 28px;
}
```

The top-right area must remain free of titles, page numbers, captions, photos with faces, or key diagram nodes. Keep at least `24px` between the logo bounds and any other meaningful content.

## Contrast Fallback

The supplied logo includes dark text. If the top-right background is dark, photographic, or textured, keep the same logo and add a flat white / paper-white safe backing behind it:

```css
.huanze-brand.needs-safe-bg {
  background: #FFFFFF;
}
```

The backing fills the existing clear-space wrapper, so adding it does not move or resize the visible logo. It has no border, radius, shadow, gradient, or decoration. It is a contrast safeguard, not a card.

## Guizang Compatibility

- Keep the selected Guizang seed template and layout recipe.
- Keep Swiss grids, Editorial ledgers, image wells, type scale, and spacing behavior unchanged.
- Replace the template accent with Huanze Orange.
- Use Huanze Gold only as a secondary functional highlight.
- Do not move content merely to make the Logo larger. Reserve the top-right safe zone before laying out the title.

## Brand QA

Before delivery, verify all of the following:

- Every rendered board contains exactly one visible Huanze Logo in the top-right.
- Logo dimensions and offsets match the output ratio.
- Logo natural aspect ratio is preserved.
- Logo pixels are not clipped by board overflow.
- No text, icon, image subject, or diagram node enters the clear space.
- The logo remains readable at a 360px-wide thumbnail.
- Palette uses Huanze Orange as the main accent and does not drift into an unrelated theme.

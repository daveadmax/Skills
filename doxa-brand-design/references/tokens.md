# DOXA core tokens

Single source of truth for colour, type, contrast, and spacing. Other references apply these tokens to a medium. They do not introduce new brand colours.

Stand: Canva brand kit `kAHGC97EByM` and brand template `EAHSE3B10UE`. Ratios below are WCAG 2 relative-luminance calculations.

## Colour roles

Monochrome carries layout, text, and structure. Terracotta is the only brand accent. Chart colours exist only to separate series. A colour has one job.

| Token | Hex | Role |
|-------|-----|------|
| `cover` | `#eeeded` | Cover and imprint background |
| `white` | `#ffffff` | Content-slide background, text on dark |
| `paper` | `#f6f6f6` | Email page background; light panel on split slides |
| `black` | `#000000` | Dark dividers, dark slides |
| `obsidian` | `#1e1e1e` | Primary text, dark surfaces |
| `secondary` | `#3d3d3d` | Body text on light grounds |
| `sand` | `#eae0d5` | Table headers; quiet process step |
| `border` | `#e8e5e0` | Hairlines and light dividers in email/web |
| `terracotta` | `#c06c53` | Brand accent: highlights, large figures, chart series |
| `terracotta-dark` | `#9f4f46` | Small text and links on light grounds |
| `sage` | `#4f735e` | Chart series |
| `ochre` | `#d39a72` | Chart series |
| `slate` | `#3a4f5c` | Chart series |

Do not use the old terracotta `#e07b54`, gold `#b8860b`, or any green/emerald accent.

### Role rules

- Terracotta `#c06c53` is for large text, figures, rules, and chart marks. It is not body text and not a small link colour.
- Small terracotta text and links use `#9f4f46`.
- Chart colours stay inside charts, legends, and direct labels. They are not decorative fills and not status colours.
- Sand `#eae0d5` is a header or quiet surface. Text on sand is `obsidian` or `black`.
- Status colours are listed below. They are not chart series. Every status also carries a symbol.

## Approved contrast pairs

Use only these pairs for text. Ratios are calculated, not estimated.

| Foreground | Background | Ratio | Allowed use |
|------------|------------|-------|-------------|
| `#1e1e1e` | `#ffffff` | 16.67:1 | Any text |
| `#1e1e1e` | `#eeeded` | 14.27:1 | Any text |
| `#1e1e1e` | `#f6f6f6` | 15.43:1 | Any text |
| `#1e1e1e` | `#eae0d5` | 12.80:1 | Any text |
| `#000000` | `#ffffff` | 21.00:1 | Any text |
| `#000000` | `#eeeded` | 17.97:1 | Any text |
| `#3d3d3d` | `#ffffff` | 10.86:1 | Any text |
| `#3d3d3d` | `#eeeded` | 9.30:1 | Any text |
| `#3d3d3d` | `#f6f6f6` | 10.05:1 | Any text |
| `#3d3d3d` | `#eae0d5` | 8.34:1 | Any text |
| `#9f4f46` | `#ffffff` | 5.70:1 | Small text and links |
| `#9f4f46` | `#eeeded` | 4.88:1 | Small text and links |
| `#9f4f46` | `#f6f6f6` | 5.28:1 | Small text and links |
| `#c06c53` | `#ffffff` | 3.81:1 | Large text only |
| `#c06c53` | `#eeeded` | 3.26:1 | Large text only |
| `#c06c53` | `#000000` | 5.51:1 | Any text |
| `#c06c53` | `#1e1e1e` | 4.38:1 | Large text only |
| `#ffffff` | `#000000` | 21.00:1 | Any text |
| `#ffffff` | `#1e1e1e` | 16.67:1 | Any text |
| `#eeeded` | `#000000` | 17.97:1 | Any text |
| `#eeeded` | `#1e1e1e` | 14.27:1 | Any text |
| `#ffffff` | `#9f4f46` | 5.70:1 | Text on dark terracotta |
| `#ffffff` | `#4f735e` | 5.32:1 | Text on sage |
| `#1e1e1e` | `#d39a72` | 6.86:1 | Text on ochre |
| `#ffffff` | `#3a4f5c` | 8.56:1 | Text on slate |

Large text means at least 18 pt regular or 14 pt bold. On a 1920×1080 Canva slide, 1 pt = 2 px, so that is 36 px regular or 28 px bold.

### Not approved for text

| Pair | Ratio | Why it fails |
|------|-------|--------------|
| `#787777` on `#ffffff` | 4.46:1 | Below AA for normal text |
| `#787777` on `#f6f6f6` | 4.13:1 | Below AA for normal text |
| `#99968f` on `#ffffff` | 2.95:1 | Below AA even for large text |
| `#99968f` on `#f6f6f6` | 2.73:1 | Below AA even for large text |
| `#c06c53` on `#ffffff` | 3.81:1 | Large text only; not body or small labels |
| `#e07b54` on `#ffffff` | 2.95:1 | Old accent; fails even large-text AA |
| `#9f4f46` on `#eae0d5` | 4.38:1 | Large text only |
| `#ffffff` on `#c06c53` | 3.81:1 | Large text only |
| `#666666` on `#1e1e1e` | 2.90:1 | Fails |

Captions and metadata on light grounds use `#3d3d3d`, not `#787777` or `#99968f`.

## Status colours

Use these in tables and scorecards. Pair every status with its symbol. Colour alone is not enough.

| Status | Hex | Symbol | On `#ffffff` | On `#eeeded` |
|--------|-----|--------|--------------|--------------|
| Positive | `#4f735e` | ▲ | 5.32:1 | 4.55:1 |
| Negative | `#9f4f46` | ▼ | 5.70:1 | 4.88:1 |
| Neutral | `#3a4f5c` | → | 8.56:1 | 7.33:1 |
| Watch | `#8a5a32` | ! | 5.85:1 | 5.01:1 |

On sand `#eae0d5`, sage is 4.09:1 and terracotta-dark is 4.38:1. There, keep the value in `#1e1e1e` and put the status colour on the symbol only.

`#8a5a32` is a status colour only. It is not a brand accent and not a chart series.

## Charts

Chart marks need at least 3:1 against the slide background, or markers / direct labels.

| Series colour | On `#ffffff` | On `#000000` | Rule |
|---------------|--------------|--------------|------|
| `#c06c53` terracotta | 3.81:1 | 5.51:1 | Line or fill is enough on white and black |
| `#4f735e` sage | 5.32:1 | 3.95:1 | Line or fill is enough on white and black |
| `#d39a72` ochre | 2.43:1 | 8.63:1 | On white: markers or direct labels required |
| `#3a4f5c` slate | 8.56:1 | 2.45:1 | On black: markers or direct labels required |

This palette is not certified colour-blind safe. Terracotta and sage sit on a red–green axis, and ochre is close to terracotta. Always pair colour with a label, marker, or direct value. Do not rely on colour alone.

## Typography

### Families

| Role | Decks (Canva) | Fallback |
|------|---------------|----------|
| Headlines, KPI figures | EB Garamond | Georgia, Times New Roman, serif |
| Body, labels, tables, footers | Sofia Sans | Inter, Source Sans 3, Segoe UI, Helvetica, Arial, sans-serif |

Sofia Sans is the body font for decks, web, and email. Inter is a fallback only. The live website still ships Inter and needs to be switched; see `web.md`.

### Weight

- EB Garamond Regular is the default for headlines.
- Semi-bold or bold is allowed on covers and dividers. The live template cover title is bold.
- Sofia Sans Bold is allowed for small subheads and key values.
- Sofia Sans Regular for small text. Sofia Sans Light only at large sizes.
- Italic key words are the signature, used sparingly. Example: „Menschen googlen nicht mehr. *Sie fragen ChatGPT.*“

### Deck scale (Canva px, 1920×1080)

Conversion: `pt = px / 2`.

| Element | Size |
|---------|------|
| Cover titles | 112–140 px (56–70 pt), bold. Default 139 px, matching the live template |
| Divider titles | 64–88 px (32–44 pt). A short divider line may go up to about 96 px |
| Slide titles | 64–88 px (32–44 pt) |
| Body | 24–30 px (12–15 pt) |
| Tables | ≥ 20 px (10 pt) |
| Footers | 16–18 px (8–9 pt) |
| Big single KPIs | 100–160 px (50–80 pt) |

Email and web scales live in `email.md` and `web.md`. They use the same families and roles, at reading sizes for those media.

## Radius

| Token | Value | Role |
|-------|-------|------|
| `radius` | `0` | Every corner |

DOXA uses no rounded corners. Boxes, cards, shapes, image frames, buttons, table cells, and chart bars always have sharp 90° corners. Radius is `0` on every medium.

## Spacing

Deck canvas: 1920×1080.

Observed template rhythm, use as the default unless the slide type needs otherwise:

- Outer margin about 56 px
- Headline inset about 108 px from the left
- Top hairline about 52 px from the top
- Footer baseline about 1012 px

Email container width and padding live in `email.md`.

## Logo

Binding logo rules live in `logo.md`. Deck placement uses the 74 × 26 px wordmark from the template.

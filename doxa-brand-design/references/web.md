# DOXA web

Use this for website pages, landing pages, and web mockups. Load `tokens.md` first.

## Precedence

The tokens file is the brand. The live site follows it. A website snapshot is not a source for new colours or type.

As of the last check, `https://doxa-intelligence.de` still ships Inter as `--font-sans`, EB Garamond as `--font-serif`, and leftover green CSS variables. Those leftovers are drift. Do not copy them into new work. The live site still needs to be switched to Sofia Sans.

## Type

- Headlines: EB Garamond, Georgia, serif
- Body: Sofia Sans, Inter, system-ui, sans-serif
- Inter is a fallback only

Reading sizes, not deck sizes:

- H1: about 40–56 px, EB Garamond Regular
- H2: about 28–36 px, EB Garamond Regular
- Body: 16–18 px, line-height about 1.6, Sofia Sans Regular
- Labels: 12–13 px, uppercase, tracked, Sofia Sans

Italic key words sparingly, same signature as the decks.

## Application

- Page background: `#f6f6f6` or `#ffffff`
- Text: `#1e1e1e` or `#3d3d3d`
- Links and small accent text: `#9f4f46`
- Large accent figures: `#c06c53`, and only at large sizes
- Hairlines: `#e8e5e0`
- Dark footer: `#1e1e1e` with `#ffffff` or `#eeeded` text

Use only approved pairs from `tokens.md`.

## Layout

Editorial page, generous whitespace, hairlines instead of card grids. A real grouping surface is allowed for a tool, a form, or a dense comparison.

Radius is `0`. Boxes, cards, shapes, image frames, buttons, table cells, and chart bars have sharp 90° corners. Do not use `border-radius` above 0, and do not use pill buttons.

Logo: dark wordmark on light pages, light wordmark on dark grounds. Minimum height 24 px. Clear space and don'ts are in `logo.md`.

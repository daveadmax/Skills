# DOXA email

Use this for HTML email. The GEO Morning Briefing is the only newsletter with a dedicated template: `../templates/geo-briefing-email.html`. Other DOXA emails follow the same tokens and structure, without copying the briefing sections.

Load `tokens.md` first.

## Scope

- This file covers layout, colour, type, and the briefing template.
- It does not cover LinkedIn voice. David's personal LinkedIn voice is `../../doxa-linkedin-voice/`.
- Newsletter copy is official DOXA voice: German, precise, no personal LinkedIn modes.

## Structure

1. Page background `#f6f6f6`
2. White container, about 600 px, generous padding
3. Header: small brand line, EB Garamond title, date
4. Sections separated by `#e8e5e0`, each with a small uppercase label
5. Footer: `#1e1e1e` with `#ffffff` or `#eeeded` text

GEO Morning Briefing sections, in order: Top Story, Weitere Meldungen, Deep Dive, Quick Tip. Keep those placeholders: `{{DATE}}`, `{{TOP_STORY}}`, `{{TOP_STORY_SOURCES}}`, `{{MORE_NEWS}}`, `{{DEEP_DIVE}}`, `{{QUICK_TIP}}`.

The briefing closes with a next step. Other emails need a next step only when they recommend an action.

## Colour

- Labels and links: `#9f4f46`
- Large accent, if any: `#c06c53`
- Body: `#1e1e1e` or `#3d3d3d`
- Captions: `#3d3d3d` on light grounds
- Do not use green, gold, `#787777`, or `#99968f` for text on white

Quick Tip is a terracotta callout, not a second accent colour.

## Type and fallbacks

Email clients often drop webfonts. Specify the brand font first, then a fallback that will actually render.

- Headlines: `'EB Garamond', Georgia, 'Times New Roman', serif`
- Body: `'Sofia Sans', Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif`

**TODO:** David still needs to decide the website body font. Email may keep Inter as the first fallback until Sofia Sans is confirmed for non-deck media.

Reading sizes:

- Title: 28 px, EB Garamond Regular
- Body: 15 px, line-height about 1.65
- Labels: 11 px, uppercase, tracked
- Footer: 12 px

## Can't Eat Money

The current GEO template still carries a sub-footer line for Can't Eat Money. **TODO:** David decides whether that line stays, and how the two brands relate. Do not add Can't Eat Money to other emails until that is decided.

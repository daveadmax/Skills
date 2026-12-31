---
name: doxa-brand-design
description: DOXA Intelligence brand design system for Canva decks, web, and email. Use when creating or reviewing DOXA presentations, slides, HTML emails, GEO briefing newsletters, landing pages, or other branded assets. Covers colour tokens, typography, contrast, charts, tables, and Canva template EAHSE3B10UE.
---

# DOXA Intelligence Brand Design

Use this skill for branded DOXA Intelligence work: Canva decks, HTML email, web mockups, and other visual assets. LinkedIn writing voice lives in the separate skill `../doxa-linkedin-voice/`.

## Philosophy

Editorial, warm, minimal. Calm, sovereign, trustworthy — ruhig, souverän, vertrauenswürdig. Monochrome base, one warm accent. The work should feel like print on fine paper, not a dashboard.

## Precedence

`references/tokens.md` is the single source of truth for colour, type, contrast, and spacing.

- Website, Canva files, emails, and older decks follow the tokens. They do not redefine them.
- If a live surface disagrees with the tokens, keep the tokens and flag the drift. Do not scrape the website to rewrite the brand.
- The Canva brand template **DOXA – Template** (`EAHSE3B10UE`, brand kit `kAHGC97EByM`) is the master for decks. Match its slide types and imagery. Token values still win if a template instance drifts.

Short drift check, only when something looks off: compare the Canva template or the live site against `references/tokens.md`. Record the mismatch. Do not start a quarterly re-extraction.

## When to load which file

| Task | Load |
|------|------|
| Any branded visual work | `references/tokens.md` first |
| Decks, slides, Canva presentations | `references/decks.md` |
| Website, landing page, web mockup | `references/web.md` |
| HTML email, including the GEO briefing | `references/email.md` |
| GEO Morning Briefing HTML | `templates/geo-briefing-email.html` plus `references/email.md` |
| Logo, clear space, co-branding | `references/logo.md` |
| LinkedIn posts or David's personal voice | `../doxa-linkedin-voice/SKILL.md` — not this skill |

## Tone

- Confident, not boastful.
- Analytical depth without jargon.
- German as the base language; English terms stay where they are the working vocabulary (GEO, Agentic RAG).
- Recommendations, closing slides, and newsletters need a next step. Other pieces do not need a "do this today" line.

## Decided defaults

- Website body font is Sofia Sans, same as decks. Inter remains only as a fallback. The live site still needs to be switched.
- Logo rules are binding in `references/logo.md`.
- DOXA stands alone. No second brand appears in DOXA materials.
- Status colours are set in `references/tokens.md` and always paired with a symbol.
- Cover titles follow the live template: about 139 px, bold.
- The imprint uses the cover layout.
- The LinkedIn company page speaks as the firm, in "wir", with no first-person line.
- New illustrations stay inside the template imagery unless they use the same quiet monochrome ink language.
- No rounded corners. Radius is `0` in `references/tokens.md`.

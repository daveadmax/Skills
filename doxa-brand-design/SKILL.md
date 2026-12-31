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
| LinkedIn posts or David's personal voice | `../doxa-linkedin-voice/SKILL.md` — not this skill |

## Tone

- Confident, not boastful.
- Analytical depth without jargon.
- German as the base language; English terms stay where they are the working vocabulary (GEO, Agentic RAG).
- Recommendations, closing slides, and newsletters need a next step. Other pieces do not need a "do this today" line.

## Open decisions for David

Leave these marked **TODO**. Do not invent the missing rules.

- Website body font: the live site still uses Inter. Decks use Sofia Sans. Decide whether the website follows Sofia Sans.
- Logo usage: light/dark variants, minimum size, clear space. Current template practice is noted in `references/decks.md`.
- Client co-branding, including the AOK logo.
- Relation of DOXA Intelligence to Can't Eat Money.
- Status colours for tables and scorecards.
- Whether the empty black last page of the current brand-template copy should become the imprint slide.
- Cover title size: the working scale allows up to ~120 px; the live template cover title is ~139 px bold.

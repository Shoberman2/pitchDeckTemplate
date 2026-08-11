---
description: Recommend the best pitch deck template for a company idea
argument-hint: <one-sentence description of your company>
---

Recommend a pitch deck template for this company idea: "$ARGUMENTS"

If no idea was provided, ask for a one-sentence description of the company before doing anything else.

## Steps

1. Read `research/themes.md` (the design-theme taxonomy), `research/advice.md` (the investor playbook — see its Part 5 on presented vs. send-ahead decks), and every `templates/*/theme.md`.
2. Profile the company idea along these axes:
   - **Audience**: consumer, SMB, enterprise, developer, investor type (pre-seed angel vs. growth fund)
   - **Stage signal**: is this pre-product (vision-led) or post-traction (numbers-led)?
   - **Deck mode**: likely presented live (favors minimal 01/02) or sent ahead to be read (favors self-sufficient 05/06)? Investors average under 3 minutes per deck (DocSend), so send-ahead decks must argue from their headlines alone.
   - **Category energy**: playful consumer brand vs. infrastructure/serious vs. regulated industry
   - **Evidence density**: does the pitch live on a few big claims or on charts and data?
   - **Tone**: warm and human vs. precise and technical vs. bold and disruptive
3. Score each template in `templates/` against that profile. Use the "Best for / Avoid when" guidance in each `theme.md`.
4. Present the recommendation:
   - **Winner** — template name, one-paragraph rationale tied to the specific idea (not generic praise), and which top-performing companies' decks it descends from (cite `research/themes.md`)
   - **Runner-up** — when they'd prefer it instead
   - A one-line note on any template that would actively hurt this pitch and why

Keep the whole answer under ~250 words. End by offering the two next steps: `/plan-pitchdeck $ARGUMENTS` to plan every slide via a multiple-choice interview (recommended), or `/pitch-new $ARGUMENTS --template <winner>` to have Claude draft everything directly.

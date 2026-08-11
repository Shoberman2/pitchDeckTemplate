---
description: Interactive multiple-choice interview that plans every slide of a pitch deck, then saves a plan /pitch-new can build from
argument-hint: <company idea>
---

Plan a pitch deck, slide by slide, for: "$ARGUMENTS"

If no idea was provided, ask for a one-sentence description of the company first.

This command is an **interview, not an essay**. Every decision is presented as multiple choice using the AskUserQuestion tool (if that tool is unavailable, fall back to numbered options in plain text). The user should mostly be clicking, not typing — but they can always pick "Other" to say it in their own words.

## Ground rules for every question

- Options must be **real drafted copy for THIS company**, not generic labels. Bad option: "Focus on the problem's cost". Good option: label "Time cost", description "Chefs lose 6+ hours a week texting farms to source ingredients".
- Read `research/advice.md` (the investor playbook) before drafting any options — every option offered must already comply with its Part 1 non-negotiables (bottom-up market math, one business model, no hedging language, momentum-led traction). Never offer the user an option an investor would flag.
- Draft each option from the company idea using the placeholder contract in `templates/PLACEHOLDERS.md` — the winning option becomes that slide's actual copy.
- Maximum 4 questions per AskUserQuestion call and 2–4 options per question. Batch the interview so it takes 3–4 calls total, not 12.
- Never invent traction numbers, market sizes, or bios as facts. Options may propose *framings*; where a real figure is needed, the plan records a clearly-marked `[replace: ...]` stand-in and the report at the end lists every figure the founder still owes.

## Interview flow

**Round 1 — Deck mode and template (2 questions).**
1. *How will this deck be used?* The experts split exactly on this axis (see `research/advice.md` Part 5), so ask first: **Presented live** (you talk over it — YC rules apply: ≤7 words a slide, one idea, huge type); **Sent ahead / read silently** (Hoffman/Harris rules apply: self-sufficient slides whose titles carry the argument — investors average under 3 minutes per deck, so it must survive alone); **Both** (a middle-density deck).
2. *Template* — score the idea against `research/themes.md` and every `templates/*/theme.md` (the same logic as `/pitch-recommend`), **weighted by deck mode**: presented favors 01/02, send-ahead favors 05/06, both favors 03/04 — but idea-fit can override mode-fit. Top-scoring template first, labeled "(Recommended)", plus the 2–3 next-best fits, each with a one-line why for this specific idea. Mention `/pitch-list` shows all six.

**Round 2 — The front half (4 questions).**
1. *Cover tagline* — 3 tagline drafts with different energies (plain-spoken / bold claim / category-defining). All ≤10 words, all passing Seibel's dumb test — Airbnb carried product, model, and market in 7 words.
2. *Problem angle* — 3 distinct framings of the pain (e.g. time cost vs. money cost vs. quality/risk cost), each with a drafted headline. Concrete facets, Airbnb-style; a named persona is a valid option for consumer ideas (Tinder opened on "Matt").
3. *Solution framing* — how the fix is stated (mechanism-led / outcome-led / before-vs-after), each with a drafted headline. At least one option should foreground **why now** — Sequoia's signature question, and the section whose investor reading time grew 65% (DocSend 2023).
4. *Product story* — what the three product points emphasize (workflow steps / capabilities / "magic moment").

**Round 3 — The back half (4 questions).**
1. *Market story* — why-now angle (behavior shift / regulation or tech unlock / incumbent weakness). Every option must be bottom-up math (users × price) or proxy evidence of existing behavior — never top-down "X% of $NB" (Hoffman: "most investors distrust TAM slides").
2. *Traction emphasis* — which numbers lead (growth rate / absolute scale / retention & love). Momentum beats scale — Coinbase led with "signups growing 20%/day". If the company is pre-traction, the options become credibility substitutes (waitlist, pilots, team-first like Intercom's 8-slide deck) — say so honestly.
3. *Competition positioning* — the win statement (new category / 10x on one axis / structural moat). Options must name real competitors — successful decks got 88% more investor time on competition (DocSend 2023), and "we have no competition" is on Kawasaki's Top Ten Lies.
4. *The ask framing* — what the raise buys (milestone-led / team-led / runway-led). Square's model: explicit amount, what it covers, which milestones it hits. This is the final slide — Hoffman: end on the ask, never on "Thanks".

**Round 3.5 — The objection (1 question).** Hoffman's rule: steer into your biggest objection early rather than hoping nobody asks (LinkedIn addressed its $0 revenue on slides 2–3). Name the 2–3 most likely objections to THIS business (e.g. "isn't this a feature, not a company?", "why won't the incumbent copy you?", cold-start problem) and ask which one to address head-on in the deck — with a drafted one-line answer per option.

**Round 4 — Images (2 questions).**
1. *Do you want images in the deck?* Options: **No images** (typography carries it — the default for most templates); **Placeholder frames** (clearly-marked boxes to drop files into later); **My own files** (you'll provide paths and they get copied into the deck).
2. If they want images (either mode), ask *which slides* with multiSelect: Cover background, Product screenshot, Team headshots. (Product screenshot is the highest-impact choice in the `03-product-first` template — its phone frame is built for one.)

If they chose "My own files", ask for the file paths in plain text after the multiple-choice rounds, and verify each path exists before recording it.

## Output

Write the plan to `decks/<company-slug>/PLAN.md`:

```markdown
# Pitch Deck Plan — <Company>

- **Idea:** <one-liner>
- **Deck mode:** presented | send-ahead | both
- **Template:** <folder name>
- **Objection to steer into:** <the chosen objection + its one-line answer>
- **Images:** none | placeholders | files (with per-slide paths)
- **Planned:** <date>

## Slide copy
For every slide: the chosen direction, then the final value for each
{{TOKEN}} on that slide (see templates/PLACEHOLDERS.md). Mark unknown
figures as [replace: ...].

## Owed by founder
Bullet list of every [replace: ...] figure still needed.
```

Finish by reporting: where the plan lives, the figures the founder still owes, and that `/pitch-new` will now build from this plan automatically (it detects `PLAN.md` by company slug — no flags needed).

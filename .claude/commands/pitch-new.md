---
description: Generate a complete pitch deck from a company idea using one of the design templates
argument-hint: <company idea> [--template <template-folder-name>]
---

Generate a full pitch deck for: "$ARGUMENTS"

If no idea was provided, ask for one.

## Step 0 — Look for a plan

Compute the company slug (kebab-case company name) and check for `decks/<slug>/PLAN.md` (created by `/plan-pitchdeck`). Also check whether any recent `decks/*/PLAN.md` obviously matches this idea if the slug guess misses.

- **Plan found:** use it as the source of truth — template choice, per-slide copy, and image preferences all come from the plan. Do not re-ask anything the plan already answers. Tell the user in one line that you're building from their plan.
- **No plan:** ask ONE multiple-choice question (AskUserQuestion tool; plain-text numbered options as fallback):
  - **"Interview me slide-by-slide" (Recommended)** — run the full interview from `.claude/commands/plan-pitchdeck.md` (read that file and follow it, including writing PLAN.md), then continue below with the resulting plan.
  - **"Draft it for me"** — you write all the copy yourself from the idea; if `--template` wasn't passed, pick one using the `/pitch-recommend` scoring logic and say in one sentence which you picked and why.

## Step 1 — Content

Read `templates/PLACEHOLDERS.md` and `research/advice.md` (the investor playbook — its Part 1 non-negotiables and Part 2 slide-by-slide guidance govern every drafting decision), then the chosen template's `template.html` and `theme.md`.

- **From a plan:** the plan's slide copy fills the tokens verbatim (polish grammar to fit the template's voice, never change chosen direction or meaning) — but still apply the playbook's non-negotiables; if a plan choice violates one (e.g. top-down TAM math), keep the user's direction while fixing the violation, and note it in the report.
- **Drafting yourself:** write like a founder, not a brochure. Apply the playbook: tagline passes Seibel's dumb test; problem slides state a pain someone measurably has today; market uses bottom-up math or proxy evidence (Airbnb-style), never top-down TAM percentages; business model is ONE model in take-rate language ("we take X%"); traction leads with momentum over scale. Match the template's voice (see `theme.md`).
- Either way: never fabricate traction, market sizes, or bios. Use clearly-marked stand-ins like `[replace: your MRR]` for figures only the founder knows.

## Step 2 — Build

1. Create `decks/<slug>/` and copy the template's `template.html` there as `index.html`.
2. Replace every `{{TOKEN}}`. No token may survive — grep for `{{` when done and fix any leftovers.
3. **Images**, per the plan (or per the "Draft it for me" default of no images):
   - *None:* nothing to do — the templates are designed to carry themselves typographically.
   - *Placeholders:* insert clearly-labeled placeholder frames at the requested slots ("Image slots" in `templates/PLACEHOLDERS.md` says where and how per template).
   - *User files:* copy each provided file into `decks/<slug>/assets/`, then insert `<img>` elements at the requested slots per the same guide. Verify every referenced file actually exists; if one is missing, use a labeled placeholder frame and flag it in the report.
4. Write `decks/<slug>/CONTENT.md`: the full slide-by-slide copy in plain markdown, so the founder can edit text without touching HTML.

## Step 2.5 — Pre-flight checklist

Before reporting, audit the finished copy against the playbook's non-negotiables (`research/advice.md` Part 1). Fix violations you can fix; flag the rest:

1. Tagline ≤ ~10 words, no jargon — a stranger could paraphrase it back (Seibel)
2. Reading ONLY the headlines in slide order makes the investment argument (Hoffman)
3. Exactly one business model on the model slide (Hoffman)
4. Market slide is bottom-up math or proxy evidence — no top-down "X% of $NB" (Hoffman, Hustle Fund)
5. Zero instances of "no competition", "conservative projections", or NDA language (Kawasaki, Feld)
6. No cumulative or vanity metrics; every number has a label (a16z, Harris)
7. No hedging adjectives/adverbs — grep the copy for "very", "extremely", "incredibly", "truly" (Hoffman)
8. The biggest objection to this specific business is addressed somewhere in the deck, not dodged (Hoffman)
9. Final slide is the ask with contact — not thanks, not appendix (Hoffman, Square)
10. The whole deck reads standalone in under 3 minutes (DocSend)

## Step 3 — Report

Where the deck lives, how to view it (`open decks/<slug>/index.html`), navigation keys (arrow keys / space), how to export PDF (print dialog → landscape), the pre-flight result (violations fixed / flags remaining), and — important — a bullet list of every `[replace: ...]` stand-in still owed by the founder. Suggest `/pitch-review <slug>` for a full scorecard against the investor playbook.

Do not modify anything inside `templates/` — templates are read-only sources; all output goes to `decks/`.

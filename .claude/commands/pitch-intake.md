---
description: Run the intake agent — research pitch decks from top-performing companies and refresh the design-theme taxonomy
argument-hint: [optional focus, e.g. "AI startups", "consumer social", "2026 decks"]
---

Run the pitch deck intake pipeline. Delegate the research to the `pitch-intake` agent (defined in `.claude/agents/pitch-intake.md`) and pass along any focus the user gave: "$ARGUMENTS".

The agent will:

1. Research publicly available pitch decks from top-performing companies (companies that went on to become unicorns, IPO'd, or are category leaders). It prioritizes primary sources: decks published by the founders themselves, reputable archives, and press coverage that reproduces real slides.
2. Analyze each deck's **design system**, not its content: typography, color, layout density, imagery style, data-visualization approach, and narrative ordering.
3. Cluster the decks into named **design themes** and update `research/themes.md`, preserving that file's existing structure (theme name, traits, example companies, when to use, template mapping).
4. Cross-check the taxonomy against the templates in `templates/`. Every theme must map to an existing template; if the research surfaces a theme no template covers, the agent flags it as a **coverage gap** at the bottom of `research/themes.md` instead of inventing a mapping.

When the agent finishes, summarize for the user:
- How many decks were reviewed and which companies were added since the last run
- Any themes that changed, merged, or emerged
- Any coverage gaps that suggest a new template should be built

## Special focus: `advice`

If the focus argument is `advice`, refresh `research/advice.md` (the investor playbook) instead of the design taxonomy. Same evidence standards as the agent's: primary sources only (investor-published essays, founder-published retrospectives, DocSend/quantitative studies with years), verify by fetching, attribute every claim by name, drop what can't be verified. Update within the file's existing structure (Parts 1–6), update its "Compiled" date, and report what changed — new advice found, numbers that moved (e.g. newer DocSend data), advice that's been contradicted.

Do not modify anything in `templates/` during intake — this command only updates research.

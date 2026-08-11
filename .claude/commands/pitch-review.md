---
description: Grade an existing pitch deck against the investor playbook and give specific fixes
argument-hint: <company-slug, path to a deck folder, or path to deck text/HTML>
---

Review a pitch deck against the investor playbook: "$ARGUMENTS"

## Locate the deck

- A slug → `decks/<slug>/` (prefer `CONTENT.md`, else `index.html`)
- A path → read what's there (`CONTENT.md`, `index.html`, a markdown outline, or exported text)
- Nothing / not found → list what's in `decks/` and ask which to review

## Review

Read `research/advice.md` in full. Grade the deck in two passes:

**Pass 1 — Non-negotiables (Part 1 of the playbook).** Check all 12. Each gets ✅ / ⚠️ / ❌ with a one-line quote of the offending copy where it fails. These are pass/fail — no partial credit for "mostly one business model."

**Pass 2 — Slide-by-slide (Part 2).** For each slide, compare against the playbook guidance and the famous-deck devices (Part 3). Note where a proven device would materially improve the slide (e.g. market slide lacks the three-number funnel; ask slide doesn't tie the amount to milestones; traction leads with scale when its growth rate is the better number).

Also check era-fit (Part 6): would this deck's evidence have worked in 2009 but not now (proxy-only validation, no unit economics)? If the deck is AI-related, is it differentiated on team and proof, or on the word "AI"?

## Report

1. **Verdict** — one sentence: would this deck survive a sub-3-minute skim by a partner who's seen 40 decks this week?
2. **Scorecard** — the 12 non-negotiables with ✅/⚠️/❌
3. **Top 3 fixes** — the highest-impact changes, each with: the current copy, the rewritten copy, and the source behind the advice (e.g. "Hoffman: headlines must carry the argument")
4. **Minor notes** — everything else, one line each

Cite sources by name throughout (Hoffman, Seibel, Kawasaki, DocSend + year) — the founder should know the advice is attributable, not invented. Offer to apply the fixes: for kit-generated decks, edit `CONTENT.md` and `index.html` in place (never `templates/`); for external decks, output the rewritten copy.

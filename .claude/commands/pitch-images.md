---
description: Search the web for relevant, license-safe images and wire them into a deck
argument-hint: <company-slug> [what you need, e.g. "cover image, farm delivery at dawn"]
---

Find and place web images for the deck: "$ARGUMENTS"

## Locate the deck

Slug → `decks/<slug>/`. Read its `PLAN.md` and `CONTENT.md` for context (company, tone, template). No slug / not found → list `decks/` and ask.

## What stock imagery may and may not do

- **Allowed:** cover/mood backgrounds, section atmosphere. That's it.
- **Never:** team headshots (stock photos presented as your team is misrepresentation to investors — full stop) or product screenshots (fake product images are worse than none; point the user to `/pitch-screenshot` for real captures).
- If the user asks for stock in a forbidden slot, explain why not and offer the honest alternative.

## Search

1. Determine which slots need images from `PLAN.md`; if unclear, ask once (multi-select): cover background / other mood imagery.
2. Use web search restricted to **free-license sources only**: Unsplash, Pexels, Pixabay (e.g. `site:unsplash.com <subject>`). Investor decks get forwarded everywhere — a copyrighted image scraped from image search is a real liability. No Getty, no random blogs, no AI-generated fake photography presented as real.
3. Pick 2–3 strong candidates per slot. Judge against the template's palette and mood (read the template's `theme.md` — a warm coral deck wants different light than a dark gradient deck).

## Download and choose

1. Download candidates with curl into `decks/<slug>/assets/candidates/` with descriptive kebab-case names. Verify each file is actually an image (`file` command) and reasonably sized (≥1200px wide for backgrounds; re-fetch a larger variant if not).
2. Build a one-page contact sheet `decks/<slug>/assets/candidates/index.html` (plain HTML, images side by side with filenames) and open it so the user sees real candidates, then ask which to use (one question per slot, multiple choice).
3. Move chosen images up to `decks/<slug>/assets/`, delete the candidates folder.

## Place and record

1. Insert per the "Image slots" guide in `templates/PLACEHOLDERS.md` (cover backgrounds get the opacity caps — text must stay readable; verify by opening the deck).
2. Write/update `decks/<slug>/CREDITS.md`: each image's source page URL, photographer, and license. Unsplash/Pexels don't require attribution, but investors do diligence — provenance should be one file away.
3. Report: what was placed where, credits recorded, and a reminder that product shots should come from `/pitch-screenshot`, not stock.

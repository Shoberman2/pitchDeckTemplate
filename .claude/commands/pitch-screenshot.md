---
description: Capture real screenshots of your product and drop them into a deck
argument-hint: <url> [company-slug] [what to capture, e.g. "dashboard, mobile checkout"]
---

Capture real product screenshots for the deck: "$ARGUMENTS"

Real product beats described product — Dropbox raised on a demo, Tinder on step-by-step screenshots. This command captures YOUR actual product (never mockups passed off as real) and places the shots in the deck.

## Locate the deck

Slug → `decks/<slug>/`; if only a URL was given, infer the deck from `decks/` contents or ask. Screenshots land in `decks/<slug>/assets/`.

## Pick the capture tool (in this order)

1. **A browser skill or connected browser already available in this session** (e.g. a project's browse/QA skill, or a connected Chrome with the user's login session). Best option for pages behind login — it reuses the user's real session.
2. **Playwright fallback** for public pages:
   ```bash
   npx -y playwright screenshot --viewport-size=1440,900 --wait-for-timeout=3000 <url> assets/<name>.png
   ```
   (First run may need `npx playwright install chromium`.) Headless — no login state.
3. **Native app / no URL:** ask the user to bring the app on screen, then capture with macOS `screencapture -x` (or tell them the hotkey ⌘⇧4 and where to drop the file).

Never ask for the user's password to log in yourself. If the page needs auth and no logged-in browser is available, ask the user to log in through the connected browser first, or capture manually.

## Capture

- **Sizes match slots:** desktop shots at 1440×900; the phone frame in `03-product-first` wants a mobile shot — capture at 390×844 (`--viewport-size=390,844`).
- Capture each screen the user named; descriptive kebab-case filenames (`dashboard-orders.png`, `mobile-checkout.png`).
- **Privacy pass before placing anything:** look at each screenshot. Real customer names, emails, revenue figures, or any PII → stop and tell the user; suggest recapturing from a demo account or explicitly confirm they're fine sharing it. Decks travel far beyond the first investor.
- Open the captures (or a quick contact sheet) so the user confirms which to use.

## Place

1. Insert per the "Image slots" guide in `templates/PLACEHOLDERS.md` — phone-frame swap for `03-product-first`, styled inline image on the Product slide for the other templates.
2. Open the deck to verify the shots actually render and nothing overflows.
3. Report: files captured, where they were placed, any privacy flags raised. Suggest `/pitch-review <slug>` if the deck hasn't been graded since content changed.

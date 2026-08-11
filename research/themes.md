# Pitch Deck Design Themes

A taxonomy of design systems observed in publicly available pitch decks from top-performing companies (unicorns, IPOs, category leaders). Maintained by the `pitch-intake` agent (`/pitch-intake`).

**Last intake run:** 2026-08-08 (seed edition — compiled from well-known published decks; run `/pitch-intake` to refresh against live sources)

---

## Theme 1: Monochrome Authority

**Template:** `templates/01-monochrome-authority/`

The deck disappears so the idea can't hide. White background, near-black text, one idea per slide in very large type, no decoration. This is the aesthetic YC explicitly coaches ("legible from the back of the room") and the spirit of Sequoia's canonical 10-slide outline.

- **Typography:** single large sans-serif, heavy weights, 6–10 word headlines
- **Color:** white/near-white background, near-black text, at most one restrained accent
- **Density:** minimal — one claim per slide, almost no bullets
- **Imagery:** rare; a single product still at most
- **Narrative order:** classic problem → solution → market
- **Example decks:** Dropbox (2007 seed, widely republished), YC Demo Day house style (ongoing), Sequoia's "Writing a Business Plan" template structure, Front (2016 Series A, published by Mathilde Collin — clean minimal slides)
- **Serves best:** any company whose core claim is strong enough to stand alone; technical founders pitching sophisticated investors who distrust polish

## Theme 2: Bold Metrics

**Template:** `templates/02-bold-metrics/`

Dark, high-contrast slides where giant numbers do the talking. Traction appears early and often; typography is condensed and loud. The design says "the results are the pitch."

- **Typography:** condensed/heavy sans, uppercase section labels, numerals displayed 3–5× body size
- **Color:** near-black background, single hot accent (Uber's early decks used red on dark)
- **Density:** low text, high signal — a metric plus one line of context
- **Imagery:** charts as heroes, minimal photography
- **Narrative order:** traction-forward; metrics surface by slide 2–3
- **Example decks:** UberCab (2008, dark slides with red accents, widely republished), Buffer (2011, famously traction-led, published by the founders), Coinbase (2012 seed, numbers-forward, published by Brian Armstrong)
- **Serves best:** post-traction companies where growth is the story; marketplaces and fintech pitching momentum

## Theme 3: Product-First Warmth

**Template:** `templates/03-product-first/`

A friendly consumer aesthetic built around showing the product. Warm brand color, rounded shapes, screenshots in device frames, human tone. The Airbnb 2009 deck is the archetype and remains the most-copied seed deck in history.

- **Typography:** rounded/humanist sans, sentence-case headlines, conversational
- **Color:** light background with a warm saturated brand accent (Airbnb's coral)
- **Density:** medium — short claims supported by visuals
- **Imagery:** product screenshots front and center, device mockups, lifestyle warmth
- **Narrative order:** problem → solution → product demo early
- **Example decks:** Airbnb / AirBed&Breakfast (2009 seed, endlessly republished and annotated), Tinder's "Match Box" concept deck (2012 era, widely circulated), Mint.com (2007 pre-launch, product-and-data forward)
- **Serves best:** consumer apps and marketplaces where seeing the product creates belief; brand-led companies

## Theme 4: Gradient Modern

**Template:** `templates/04-gradient-modern/`

The contemporary SaaS/infrastructure look: deep navy-to-black backgrounds, luminous gradient accents, glassy cards, restrained grid textures. Descends from the Stripe/Linear visual language that dominated 2020s developer-tool branding and shows up across modern AI and devtool decks.

- **Typography:** geometric sans, tight tracking, gradient-filled display headlines
- **Color:** dark base, indigo→cyan or violet→magenta gradient accents
- **Density:** low-medium, generous negative space
- **Imagery:** abstract glows, UI screenshots on dark, architecture diagrams
- **Narrative order:** vision-led open, then product, then market pull
- **Example decks:** the prevailing house style of 2020s devtool/AI seed decks shaped by Stripe's and Linear's public brand systems; common across recent YC AI-infra batches (style observation — individual decks rarely published)
- **Serves best:** developer tools, AI/infrastructure, technical products selling a modern platform vision

## Theme 5: Editorial Narrative

**Template:** `templates/05-editorial-narrative/`

The deck as a magazine feature: serif display type, chaptered structure, pull quotes, generous whitespace. Reads more than it presents — built for decks that get emailed and read silently.

- **Typography:** serif display headlines over sans body, drop caps/chapter numbers, full sentences
- **Color:** cream/paper background, ink text, one muted accent
- **Density:** higher text tolerance — written to be read, not presented
- **Imagery:** editorial photography, occasional full-bleed image slides
- **Narrative order:** story arc — world change → tension → resolution → proof
- **Example decks:** LinkedIn (2004 Series B — dense, essay-like slides, published with Reid Hoffman's slide-by-slide commentary), WeWork (2014 Series D era, glossy magazine styling — a design reference and a content cautionary tale), brand-led decks in DTC/media categories
- **Serves best:** mission-driven companies, brand/media/DTC, second-time founders telling a contrarian story; send-ahead decks

## Theme 6: Data Room

**Template:** `templates/06-data-room/`

The enterprise evidence deck: structured header bars, small-caps labels, tables and charts with real axes, disciplined small type. Design communicates rigor — the aesthetic of a company that already operates like a public company.

- **Typography:** neutral sans at modest sizes, strict hierarchy, labeled everything
- **Color:** white/light-gray base, one institutional blue accent
- **Density:** high — tables, multi-series charts, footnotes are welcome
- **Imagery:** none decorative; every graphic is data
- **Narrative order:** market structure → wedge → economics → expansion
- **Example decks:** LinkedIn (2004 Series B — also the density archetype), Mint.com (2007 — heavy competitive matrices and unit economics), the standard growth-stage/Series C+ diligence-deck style
- **Serves best:** enterprise sales-led companies, fintech/regulated industries, growth rounds where unit economics are the pitch

---

## Coverage gaps

*None currently. The intake agent appends here when research surfaces a theme (≥2 verified decks) that no template in `templates/` covers.*

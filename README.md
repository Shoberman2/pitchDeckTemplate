# Pitch Deck Kit

**A Claude Code template repo that plans, designs, and generates investor pitch decks.** Six design themes reverse-engineered from the most famous fundraising decks ever made (Airbnb, Uber, LinkedIn, Buffer, Coinbase, Dropbox), a multiple-choice interview that plans every slide, and an investor playbook distilled from verified advice by the people who actually write checks — enforced automatically on every deck the kit produces.

You describe your company. The kit interviews you, picks a design with a real lineage, writes founder-grade copy that follows the rules investors have published, and hands you a self-contained HTML deck you can present with arrow keys or print straight to PDF.

---

## Compare the six themes

Select a cover to enlarge it. Each deck uses the same sample company. Open the [local gallery](examples/index.html) after cloning to try every deck.

| Monochrome Authority | Bold Metrics | Product First |
|---|---|---|
| [![Monochrome Authority cover](examples/01-monochrome-authority/cover.jpg)](examples/01-monochrome-authority/cover.jpg) | [![Bold Metrics cover](examples/02-bold-metrics/cover.jpg)](examples/02-bold-metrics/cover.jpg) | [![Product First cover](examples/03-product-first/cover.jpg)](examples/03-product-first/cover.jpg) |

| Gradient Modern | Editorial Narrative | Data Room |
|---|---|---|
| [![Gradient Modern cover](examples/04-gradient-modern/cover.jpg)](examples/04-gradient-modern/cover.jpg) | [![Editorial Narrative cover](examples/05-editorial-narrative/cover.jpg)](examples/05-editorial-narrative/cover.jpg) | [![Data Room cover](examples/06-data-room/cover.jpg)](examples/06-data-room/cover.jpg) |

## Quick start

```bash
# Use this repo as a GitHub template (green "Use this template" button), or:
git clone git@github.com:Shoberman2/pitchDeckTemplate.git my-pitch
cd my-pitch
claude
```

Then, inside Claude Code:

```
/plan-pitchdeck a marketplace that connects local farms with restaurants
/pitch-new a marketplace that connects local farms with restaurants
/pitch-review farm-restaurant-marketplace
```

That's the whole loop: **plan → build → grade**. Your deck lands in `decks/<company-slug>/index.html`.

---

## The command order

Run them in this sequence. Steps 1–3 are optional; 4–6 are the core loop.

| # | Command | What it does | When to run it |
|---|---------|--------------|----------------|
| 1 | `/pitch-list` | Gallery of the six design templates | *Optional* — browse before you start |
| 2 | `/pitch-intake [focus]` | Research agent refreshes the design taxonomy from real published decks (`advice` focus refreshes the investor playbook instead) | *Optional* — ships pre-seeded; refresh occasionally |
| 3 | `/pitch-recommend <idea>` | Scores your idea against the taxonomy, recommends a template with reasoning and a runner-up | *Optional* — a fast read before committing to the interview |
| 4 | `/plan-pitchdeck <idea>` | **The interview.** Multiple-choice, slide by slide: deck mode, template, tagline, problem angle, market story, which objection to steer into, images. Saves `decks/<slug>/PLAN.md` | Start here for a real deck |
| 5 | `/pitch-new <idea>` | **The build.** Finds your `PLAN.md` automatically, fills the template, runs a 12-point pre-flight against the investor playbook, outputs HTML + editable markdown | After planning (or standalone — it offers the interview if no plan exists) |
| 6 | `/pitch-screenshot <url> [slug]` | Captures real screenshots of **your** product (connected browser or Playwright) with a privacy pass, and places them in the deck's image slots | *Optional* — after building, if your deck shows the product |
| 7 | `/pitch-images <slug>` | Web-searches free-license sources (Unsplash/Pexels/Pixabay) for cover/mood imagery, contact-sheet to choose, records credits. Refuses stock for team or product shots | *Optional* — after building, for atmosphere only |
| 8 | `/pitch-review <slug or path>` | **The grade.** 12-point scorecard, top fixes with rewritten copy, every finding attributed to its source (Hoffman, Seibel, DocSend…) | Last — and again after every edit |

Minimal path: `/pitch-new <idea>` alone works — it will offer to interview you or just draft everything itself.

---

## How it works

The repo is a pipeline of four layers. Commands read downward; nothing writes upward.

```mermaid
flowchart LR
    R[research/<br/>themes.md · advice.md] --> C[".claude/commands/<br/>the eight /pitch commands"]
    T[templates/<br/>6 themes + placeholder contract] --> C
    C --> D[decks/<br/>your generated decks]
    A[".claude/agents/pitch-intake<br/>research agent"] -. maintains .-> R
```

**Layer 1 — Research (`research/`).** Two knowledge files the commands consult on every run:
- `themes.md` — the design-theme taxonomy: which famous decks used which visual systems, what traits define each theme, and which template implements it. Maintained by the intake agent.
- `advice.md` — the investor playbook: verified, attributed advice (Reid Hoffman's annotated LinkedIn Series B essay, YC partners Kevin Hale/Geoff Ralston/Michael Seibel, Sequoia's canonical outline, Guy Kawasaki's 10/20/30 and Top Ten Lies, a16z's metrics rules, Brad Feld on NDAs), founder-published retrospectives (Buffer, Front, Coinbase, Intercom), and DocSend's 2015–2024 studies. Organized into 12 non-negotiables, slide-by-slide guidance, famous-deck devices, the data, expert disagreements, and era shifts.

**Layer 2 — Templates (`templates/`).** Six folders, each holding:
- `theme.md` — the design rationale: lineage (which real decks it descends from), voice, design tokens, best-for / avoid-when.
- `template.html` — a fully self-contained slide deck: zero dependencies, keyboard navigation (arrows / space / Home / End), scroll-snap slides, slide counter, print CSS for one-slide-per-page PDF export.

All six share one placeholder contract — `templates/PLACEHOLDERS.md` defines the 41 `{{TOKEN}}`s (cover, problem, solution, product, market, model, traction, competition, team, ask) plus three optional image slots (cover background, product screenshot, team headshots). Because every template speaks the same contract, any plan can build into any template.

**Layer 3 — Commands (`.claude/commands/`).** The eight `/pitch-*` slash commands. They read the research and templates, never modify them, and write only to `decks/`. The playbook is enforced, not decorative: the interview only offers options that already comply (bottom-up market math, one business model, named competitors), the builder runs a pre-flight, and the reviewer grades with attribution. The two image commands carry hard honesty rules: stock photos may set mood but never impersonate your team or your product — product shots come from real captures of your actual platform.

**Layer 4 — Output (`decks/`).** One folder per company: `PLAN.md` (your interview answers), `index.html` (the deck), `CONTENT.md` (all copy in plain markdown so you can edit text without touching HTML), and `assets/` (your images, if any). Figures only you can know are never invented — they appear as `[replace: your MRR]` stand-ins, and every command reports which ones you still owe.

**The research agent (`.claude/agents/pitch-intake.md`)** keeps Layer 1 honest: it studies publicly available decks from companies that reached unicorn status or IPO'd, analyzes design systems (typography, color, density, narrative order — not content), and updates the taxonomy. Evidence rules: primary sources only, verify by fetching, a theme needs two verified decks, unverifiable claims get dropped. If it finds a theme no template covers, it flags a coverage gap rather than guessing.

---

## The templates

| Template | Theme | Descends from | Best for |
|---|---|---|---|
| `01-monochrome-authority` | Monochrome Authority | Dropbox '07, YC house style, Sequoia outline | Ideas strong enough to stand alone; pre-seed |
| `02-bold-metrics` | Bold Metrics | Uber '08, Buffer '11, Coinbase '12 | Post-traction rounds where growth is the story |
| `03-product-first` | Product-First Warmth | Airbnb '09, Tinder, Mint '07 | Consumer apps and marketplaces; brand-led pitches |
| `04-gradient-modern` | Gradient Modern | Stripe/Linear-era devtool language | Developer tools, AI/infrastructure platforms |
| `05-editorial-narrative` | Editorial Narrative | LinkedIn '04 Series B, glossy DTC decks | Mission-driven stories; send-ahead decks |
| `06-data-room` | Data Room | LinkedIn '04, Mint matrices, Series C+ style | Enterprise, fintech/regulated, growth rounds |

**Previews:** open `examples/index.html` for a gallery of all six filled with the same sample company, so the only thing that changes between them is the design.

One axis matters more than taste: **will the deck be presented live or sent ahead?** Investors average under 3 minutes per deck (DocSend), and the experts' rules genuinely conflict across this line — YC wants ≤7 words per slide for a stage, Hoffman wants self-sufficient slides whose titles alone carry the argument for an inbox. The interview asks this first; minimal templates (01, 02) suit the stage, readable ones (05, 06) suit the inbox, and 03/04 sit in between.

---

## The 12 non-negotiables (short form)

The full versions with sources live in `research/advice.md`. Every generated deck is checked against:

1. Tagline passes the "dumb test" — no jargon, a stranger can paraphrase it (Seibel)
2. Headlines alone make the investment argument (Hoffman)
3. One idea per slide, key text at the top (Hale)
4. Exactly one business model (Hoffman — three revenue streams was his own confessed mistake)
5. Market = bottom-up math or proxy evidence, never top-down TAM % (Hoffman, Hustle Fund)
6. Never "no competition," never "conservative projections," never ask for an NDA (Kawasaki, Feld)
7. No cumulative charts, no vanity metrics, label every axis (a16z)
8. No hedging adjectives — "very" tells investors where to probe (Hoffman)
9. Steer into your biggest objection early (Hoffman — LinkedIn addressed its $0 revenue on slide 2)
10. End on the ask, never on "Thanks" (Hoffman, Square)
11. The deck survives a sub-3-minute unnarrated skim (DocSend)
12. Core deck stays tight; objections go in an appendix (DocSend: successful pre-seed decks average 16 slides vs. 19 for failures)

---

## Customizing

- **Your own theme:** copy a template folder, restyle the CSS, describe it in `theme.md`, add it to `research/themes.md` — the recommender and interview pick it up automatically.
- **Your own slides:** the placeholder contract is the only coupling. Add tokens to `templates/PLACEHOLDERS.md` and to the templates you care about.
- **Global commands:** the commands work when Claude Code is opened in this repo. To use them from any directory, create thin wrappers in `~/.claude/commands/` that say "read `<repo path>/.claude/commands/<name>.md` and follow it, resolving all paths against `<repo path>`" — one source of truth, available everywhere.
- **Refresh the research:** `/pitch-intake` re-verifies the design taxonomy against live sources; `/pitch-intake advice` does the same for the investor playbook (DocSend's numbers move every year).

## A note on honesty

Two things this kit will not do: invent your numbers (unknown figures always appear as marked `[replace: …]` stand-ins), and pretend a deck is the product. The founders behind the famous decks are blunt about this — Joel Gascoigne called Buffer's deck "average" and credits traction; Brian Armstrong called Coinbase's slides "crude"; and WeWork's beautiful Series D raised $355M for a business that went bankrupt. A great deck earns you three minutes of attention. What it argues for has to be real.

## License

MIT — see [LICENSE](LICENSE).

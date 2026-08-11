# Placeholder Contract

Every `template.html` in this folder uses the same `{{TOKEN}}` placeholders. `/pitch-new` replaces all of them; none may survive in a generated deck. Tokens marked *(short)* should stay under ~8 words in minimal themes.

## Cover
| Token | Content |
|---|---|
| `{{COMPANY}}` | Company name |
| `{{TAGLINE}}` | One-line description *(short)* |
| `{{PRESENTER}}` | Founder name(s) |
| `{{DATE}}` | Month + year |

## Problem
| Token | Content |
|---|---|
| `{{PROBLEM_HEADLINE}}` | The pain, stated plainly *(short)* |
| `{{PROBLEM_1}}` `{{PROBLEM_2}}` `{{PROBLEM_3}}` | Three concrete facets of the pain |

## Solution
| Token | Content |
|---|---|
| `{{SOLUTION_HEADLINE}}` | What the product does *(short)* |
| `{{SOLUTION_BODY}}` | 1–3 sentences on how it kills the problem |

## Product
| Token | Content |
|---|---|
| `{{PRODUCT_HEADLINE}}` | How it works *(short)* |
| `{{PRODUCT_POINT_1}}` `{{PRODUCT_POINT_2}}` `{{PRODUCT_POINT_3}}` | Three capabilities or steps |

## Market
| Token | Content |
|---|---|
| `{{MARKET_TAM}}` `{{MARKET_SAM}}` `{{MARKET_SOM}}` | Dollar figures (e.g. `$14B`) |
| `{{MARKET_NOTE}}` | One line on why now |

## Business model
| Token | Content |
|---|---|
| `{{MODEL_HEADLINE}}` | How you charge *(short)* |
| `{{MODEL_BODY}}` | Pricing / unit economics in 1–3 sentences |

## Traction
| Token | Content |
|---|---|
| `{{TRACTION_METRIC_1}}` `{{TRACTION_METRIC_2}}` `{{TRACTION_METRIC_3}}` | The numbers (e.g. `4,200`) |
| `{{TRACTION_LABEL_1}}` `{{TRACTION_LABEL_2}}` `{{TRACTION_LABEL_3}}` | What each number is |

## Competition
| Token | Content |
|---|---|
| `{{COMPETITION_HEADLINE}}` | Your position *(short)* |
| `{{ADVANTAGE_1}}` `{{ADVANTAGE_2}}` `{{ADVANTAGE_3}}` | Why you win |

## Team
| Token | Content |
|---|---|
| `{{TEAM_NAME_1}}` `{{TEAM_NAME_2}}` `{{TEAM_NAME_3}}` | Names |
| `{{TEAM_ROLE_1}}` `{{TEAM_ROLE_2}}` `{{TEAM_ROLE_3}}` | Role + one credibility line each |

## Ask
| Token | Content |
|---|---|
| `{{ASK_AMOUNT}}` | Raise amount (e.g. `$2M seed`) |
| `{{ASK_USE_1}}` `{{ASK_USE_2}}` `{{ASK_USE_3}}` | Use of funds |
| `{{CONTACT_EMAIL}}` | Contact |

## Rules for fill-in

- Never fabricate traction, market sizes, or bios. Where the founder must supply a real figure, insert a visibly-marked stand-in like `[replace: your MRR]`.
- Match the template's voice (each `theme.md` describes it).
- After replacement, `grep -r "{{" decks/<slug>/` must return nothing.

## Image slots (optional)

Templates carry themselves typographically — images are opt-in, chosen during `/plan-pitchdeck`. There are no image `{{TOKEN}}`s; images are inserted by editing the generated `index.html` after fill-in. Files live in `decks/<slug>/assets/` and are referenced relatively (`assets/<file>`). Three supported slots:

**Cover background** — add to the first `.slide` as a full-bleed layer behind the text:
```html
<img src="assets/cover.jpg" alt="" style="position:absolute; inset:0; width:100%; height:100%; object-fit:cover; opacity:0.18; z-index:-1;">
```
(add `position:relative` to that slide if it lacks it; on light templates keep opacity ≤ 0.2 so text stays readable, on dark templates ≤ 0.35).

**Product screenshot** — per template:
- `03-product-first`: replace the inner `<div class="screen">…</div>` of the phone frame with `<img class="screen" src="assets/product.png" alt="Product screenshot" style="object-fit:cover;">` — the frame is built for this.
- All others: on the Product slide, append `<img src="assets/product.png" alt="Product screenshot" style="margin-top:4vmin; max-width:70vmin; border-radius:12px; box-shadow:0 12px 40px rgba(0,0,0,0.25);">`.

**Team headshots** — in each team member block, insert before the name:
```html
<img src="assets/team-1.jpg" alt="{{TEAM_NAME_1}}" style="width:9vmin; height:9vmin; border-radius:50%; object-fit:cover; margin-bottom:2vmin;">
```
(in `03-product-first`, replace the numbered `.avatar` div instead).

**Placeholder mode** — same slots, but instead of `<img>` insert a labeled frame so the founder can't miss it:
```html
<div style="display:flex; align-items:center; justify-content:center; border:2px dashed currentColor; opacity:0.5; border-radius:12px; min-height:24vmin; margin-top:4vmin; font-size:2vmin;">Drop image here: assets/product.png</div>
```

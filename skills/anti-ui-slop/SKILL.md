---
name: anti-ui-slop
description: Reject generic AI-generated UI defaults with a design contract before generation and a countable finish gate after. Use when building or restyling any landing page, dashboard, or marketing UI with an agent, or when output "looks like every AI template".
---

# Anti UI slop

AI UI slop is not ugly — it is average. It is the statistical center of every landing page ever scraped: purple-blue gradient, three feature cards with icon tiles, a badge that says "Introducing", gray text on tinted backgrounds, and a hero that could belong to any product. It looks finished and says nothing.

You do not fix slop by asking for "more creativity". You fix it with a contract before generation and counts after.

## Step 1: Write the design contract (before any layout)

Four lines, written down, before code:

1. **Audience:** one specific person in one specific situation. Not "developers" — "a solo founder checking yesterday's revenue on her phone at 7am".
2. **One job:** the single thing this screen must accomplish. If it has three jobs, it has none; rank them and design for the first.
3. **The default we reject:** name the template this would become if nobody decided anything. "Generic SaaS hero: gradient headline, two buttons, logo strip, three cards." Naming it makes it avoidable.
4. **The winning element:** the one thing a visitor should remember or do. Everything else is support and stays quiet.

Add two dials, set deliberately:

- **Density:** airy marketing / balanced product / dense tool. Pick one; mixing densities is how dashboards end up with landing-page padding.
- **Character:** one adjective with a consequence. "Precise" → mono labels, hairlines, tabular numbers. "Warm" → larger radius, softer contrast, humanist type. An adjective without a consequence is decoration.

## Step 2: Reject the defaults

These are banned unless the contract gives a specific reason:

- Purple-to-blue (or any two-hue) gradients as the primary visual idea
- Card inside a card inside a card; borders used as the only hierarchy
- A decorative icon tile above every heading
- Gray text on a colored background (it vibrates and fails contrast)
- The same border radius on everything, regardless of nesting
- Centered everything: centered hero, centered cards, centered footer
- Fake social proof: invented logos, invented testimonials, invented statistics
- Emoji as interface icons
- Three identical feature cards as the entire argument
- A headline that names a category instead of a benefit ("The modern platform for teams")

Replace each banned default with a decision: real content, a real screenshot or diagram, an asymmetric layout with a reason, one accent hue used sparingly, type that carries hierarchy instead of boxes.

## Step 3: Build with real content

- Use the product's real words, real numbers (with sources), and real states — empty, loading, error, success. Lorem ipsum hides every layout problem.
- Stress-test with edge content: a 40-character name, a zero state, a price with five digits, a table with one row. Slop survives on perfect sample data.
- One accent hue. If a second hue appears, it must mean something (danger, success) and be named in the contract.

## Step 4: The finish gate (count, don't vibe)

Render the result and look at it at phone size. Then count:

- [ ] Accent hues: **1** (plus semantic danger/success if used)
- [ ] Gradients without a contract reason: **0**
- [ ] Nested card levels: **≤ 1**
- [ ] Icon tiles above headings: **0** unless each icon carries distinct meaning
- [ ] Radius values: all from **one scale**, concentric when nested (outer = inner + padding)
- [ ] Text styles: all from **one type scale**; headings wrap without orphan words
- [ ] Gray-on-color text: **0**
- [ ] Invented stats/testimonials/logos: **0**
- [ ] Emoji as icons: **0**
- [ ] The winning element is identifiable in a 3-second glance: **yes**

If a count fails, fix the single highest-impact failure, re-render, and recount. Maximum three rounds; if it still fails, the contract was wrong — rewrite the contract, not the CSS.

## Good vs bad

**Bad:** "Build a modern landing page for our analytics tool." → gradient hero, badge, three cards, logo strip. Could be any product.

**Good:** "Audience: solo founders checking revenue on a phone. One job: prove the morning number is trustworthy. Reject: generic SaaS hero. Winning element: one huge, live-looking revenue figure with yesterday's delta. Density: balanced. Character: precise — mono labels, tabular numbers, hairlines, one lime accent on near-black." → a page only this product could have.

## Rules for the agent using this skill

- Refuse to start layout before the four contract lines exist. Ask for them or draft them and show your draft.
- When you catch yourself reaching for a banned default, name it and choose the deliberate alternative out loud.
- Report the finish-gate counts with the delivery. "Looks clean" is not a report.

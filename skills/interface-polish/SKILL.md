---
name: interface-polish
description: The small interface details that separate shipped from almost — concentric radius, optical alignment, shadows vs borders, tabular numbers, hit areas, text wrapping. Use for a polish pass on existing UI, before shipping a screen, or when a UI works but feels slightly off.
---

# Interface polish

Polish is not a vibe. It is a list of small, checkable decisions that most generated UI gets wrong in the same ways. Work through them in order; each one is a count or a measurement, not an opinion.

## 1. Concentric border radius

Nested rounded corners must be concentric: **outer radius = inner radius + padding**.

- Card padding 16px, inner image radius 8px → card radius 24px.
- Same radius on parent and child is the single most common "something feels off" cause.
- Keep one radius scale for the product (e.g. 6 / 10 / 16 / 24) and derive nested values from it.

## 2. Optical alignment over mathematical alignment

Eyes beat rulers:

- Icons next to text: align to the text's optical center (roughly x-height), not the line box. Play triangles and arrows need a 1–2px nudge toward their visual weight.
- Buttons with an icon + label: reduce padding on the icon side by ~2px; equal padding looks unequal.
- Large display type: hang punctuation and pull the first letter slightly left of the text column edge.
- Numbers in a column: right-align, and align on the decimal point when decimals exist.

## 3. Shadows for elevation, borders for structure

- A border says "these are separate regions". A shadow says "this floats above that".
- Pick one per relationship. Border + heavy shadow + tinted background on the same card is three answers to one question.
- Shadows: large blur, low opacity, slight vertical offset, tinted toward the background hue — never pure black at high opacity.
- In dark mode, elevation reads better as a lighter surface than as a shadow. Raise the surface, keep the shadow subtle or drop it.

## 4. Tabular numbers anywhere numbers change or align

Timers, prices, counters, tables, stats: use `font-variant-numeric: tabular-nums`. Proportional digits make values jitter as they update and columns refuse to line up. This is a one-line fix with an outsized "feels engineered" payoff.

## 5. Hit areas

- Minimum target 44×44px on touch, even if the visible glyph is 16px. Grow the padding, not the icon.
- Adjacent targets need separation; two 44px targets sharing an edge will mis-tap.
- The whole row/card should be the target when it navigates — not just the chevron.

## 6. Text wrapping

- Headings: `text-wrap: balance`. Body: `text-wrap: pretty` where supported.
- No orphaned single word on the last line of a heading; adjust size or copy before accepting it.
- Measure: 45–75 characters per line for body text. Full-width paragraphs on desktop are a readability bug.
- Truncation needs a reason and an escape (tooltip, expand, detail view). Never truncate the one value the user came for.

## 7. Spacing rhythm

- One spacing scale, used everywhere (4px base is a good default). Off-scale values (13px, 27px) are how screens drift apart.
- Space *between* groups must exceed space *within* groups, or grouping reads as noise. If related items are 12px apart, unrelated groups start at 24px+.
- Align to a shared edge: pick the left edge of the content column and let everything — headings, cards, buttons — respect it or break it deliberately.

## 8. States are part of polish

- Focus-visible ring on every interactive element, visible against every background it can sit on. Removing outlines without a replacement is not minimalism, it is breakage.
- Hover must not move layout. Disabled must still be readable. Loading should preserve the layout it replaces (skeleton with the same dimensions, not a spinner that collapses the page).
- Empty states explain what will appear and offer the action that creates it.

## 9. Color discipline

- One accent hue for action; semantic hues (danger/success/warning) only for meaning.
- Text contrast: 4.5:1 body, 3:1 large text — measured, not eyeballed.
- Never gray text on a colored background; use a tint of the background hue or white/black at reduced opacity.
- Neutrals tinted slightly toward the brand hue look intentional; pure gray next to a saturated accent looks dirty.

## Polish pass workflow

1. Screenshot the screen at phone size and desktop size.
2. Walk sections 1–9 in order; list violations with locations.
3. Fix in batches by section (all radius, then all numbers…), re-screenshot.
4. Stop when the checklist below passes — polish has diminishing returns, and the last 2% should not eat the roadmap.

## Finish gate

- [ ] Nested radii concentric; all radii from one scale
- [ ] Icons optically aligned; icon-side button padding reduced
- [ ] Each surface uses shadow *or* border per relationship, not both loudly
- [ ] Tabular numbers on every changing/aligned figure
- [ ] All touch targets ≥ 44px
- [ ] No orphan words in headings; body measure 45–75ch
- [ ] All spacing on one scale; group gaps > item gaps
- [ ] Focus-visible, hover, disabled, loading, empty states present and layout-stable
- [ ] Contrast measured ≥ 4.5:1 / 3:1; no gray-on-color text

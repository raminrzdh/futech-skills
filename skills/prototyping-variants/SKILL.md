---
name: prototyping-variants
description: Explore a design direction by building three deliberate variants and comparing them against stated criteria, instead of iterating one guess. Use when a screen or flow could go several ways, when feedback is "show me options", when the team is stuck debating in the abstract, or before committing to a layout, density, or interaction model.
---

# Prototyping variants

One prototype invites one reaction: "make the logo bigger." Three deliberate variants invite a decision. The point is not more options — it is making the trade-offs visible so the choice is about criteria, not taste argued in the abstract.

The failure mode to avoid is three skins of the same idea: same layout, different accent color. Variants must differ in a decision that matters.

## Step 1: Name the decision

Before building anything, write the question the variants will answer:

- "Does this dashboard lead with one big number or a scannable grid?"
- "Is onboarding a wizard, a checklist, or a single page?"
- "Dense tool for daily users, or airy page for first impressions?"

If you cannot name the decision, you are not prototyping; you are decorating. Also name the audience, the one job of the screen, and the constraints every variant must respect (tokens, components, content).

## Step 2: Build three, on purpose

Use axes that force real differences. A reliable trio:

1. **Safe** — the pattern users already know, executed well. This is the baseline every other variant must beat, and often the right answer.
2. **Bold** — one strong idea taken seriously: the huge number, the single-column story, the gesture-first flow. It will be wrong in places; that is how you learn where the boundary is.
3. **Dense / efficient** — optimized for the repeat user: more on screen, keyboard-first, fewer taps, less ceremony.

Other axes when they fit the decision: guided vs. freeform, visual vs. textual, automated vs. manual control. Pick the axis that matches the named decision; keep content, data, and copy identical across variants so the comparison is honest. Real content only — lorem ipsum makes every variant look equally fine.

Keep each variant cheap: one screen or one flow, real states for the critical path (empty, loading, error), no polish beyond legibility. You are buying information, not shipping.

## Step 3: Compare against criteria, in writing

Decide the criteria before looking, or the prettiest variant wins by default. Score each variant 1–5, with one line of evidence per score:

| Criterion | Question |
|---|---|
| First-glance clarity | In 3 seconds, is the one job obvious? |
| Task speed | Taps/seconds for the primary task, counted |
| Learnability | Would a first-time user succeed unaided? |
| Repeat-use cost | Does it stay fast on the 50th use? |
| Edge-case survival | Long names, zero state, errors, small screen |
| Build cost | New components vs. existing system parts |
| Brand fit | Does it sound and look like this product? |

Count what can be counted: taps, seconds, invented components, off-system values. A variant that wins on vibes and loses on counts is a warning, not a winner.

## Step 4: Pick, merge, or kill

Three legitimate outcomes:

- **Pick one.** State which criteria decided it. Archive the others; do not keep them alive as "maybe later" branches.
- **Merge.** Take the winning structure from one and a named element from another ("safe layout, bold hero number, dense table"). Merging everything produces the average nobody chose.
- **Kill all three.** If every variant fails a criterion that matters, the decision was framed wrong. Rewrite the question; that is a successful prototype, not a failed one.

Kill criteria, stated in advance, keep this honest: e.g. "any variant needing a new component family is out", "if task speed exceeds 3 taps, out", "if it cannot survive the empty state, out."

## Presenting variants

- Same viewport, same data, side by side or one click apart.
- Label each with its bet in one line: "B bets users check one number."
- Walk the primary task in each; do not narrate features.
- End with the criteria table filled in and a recommendation with a reason. "Here are three options, you pick" outsources the job.

## Rules for the agent using this skill

- Refuse to build variants before the decision and criteria exist; draft them and show your draft if they are missing.
- Variants differ in structure or interaction, never only in color, radius, or copy tone.
- Identical real content across variants; flag any content you invented.
- Report scores with evidence and counts, then recommend. Do not hide behind neutrality when the criteria point one way.

## Finish gate

- [ ] The decision being tested is written in one sentence
- [ ] Three variants differ on a named axis, same real content
- [ ] Criteria and kill criteria stated before scoring
- [ ] Scores include counts (taps, seconds, new components), not vibes
- [ ] Outcome is pick / merge / kill, with the deciding criteria named
- [ ] Losing variants archived, not left as zombie branches

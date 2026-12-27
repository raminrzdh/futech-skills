---
name: ui-research
description: Research how strong products solve a UI problem before building — compare 4-6 references on the same axes, label evidence quality, and end with one fitted recommendation. Use before building a nontrivial component or flow (command palette, date picker, upload, onboarding), when a team is debating patterns from memory, or when an agent is about to invent a solution that the industry has already debugged.
---

# UI research

Most UI problems you are about to solve have already been solved, broken, fixed, and argued about by products with more users than you. Building from memory means rediscovering their edge cases one bug report at a time. Research is not copying a screenshot — it is borrowing the *decisions*, with the context that made them right.

## When to use it — and when not to

**Use it** when the component has behavior, not just looks: keyboard interaction, async states, destructive actions, drag, search, payments, anything where the unhappy path matters more than the happy one.

**Skip it** for a static marketing section or a pattern your design system already specifies. Researching a button is procrastination.

## Step 1: Frame the question

Write one sentence before opening anything: *"How should [component] behave for [user] doing [job], given [our constraints]?"* Constraints are part of the question — framework, design system, mobile-first, accessibility bar. A pattern right for a desktop power tool can be wrong for a phone-first app.

## Step 2: Pick 4–6 references, deliberately mixed

- **2–3 leaders in your category** — the products your users already know. Their patterns are the expectations you inherit.
- **1 outside the category** — the same interaction in a different world. A music app's queue, a banking app's confirmation, a game's inventory grid. This is where the non-obvious idea lives.
- **1 open-source implementation** — because you can read the source. Edge cases, ARIA wiring, and focus management are visible in code in a way no screenshot reveals.

Prefer products you can operate over galleries of stills. Cap at six; the seventh reference adds screenshots, not insight.

## Step 3: Evaluate every reference on the same axes

Same questions, every product, or you are comparing impressions. Use this table and fill every cell — "not tested" is an honest entry, a blank is not.

| Axis | What to record |
|---|---|
| States | Empty, loading, error, partial, success — which exist, how each looks and recovers |
| Keyboard | Full path without a mouse: entry, navigation, escape, focus return after close |
| Touch | Target sizes, gestures, what happens on long-press, drag, and interrupted gestures |
| Motion | What animates, duration feel, whether motion explains origin/destination or decorates |
| Copy | Labels, error wording, confirmation text — steal the *structure*, not the words |
| Edge cases | Long names, zero items, 10,000 items, slow network, permission denied, offline |

Operate it. Tab through it. Break it with a 60-character name. A reference you only looked at told you how it photographs, not how it behaves.

## Step 4: Label the evidence

Every claim in your notes gets a label, so the recommendation never rests on a guess dressed as a fact:

- **Read in source** — seen in code or official docs. Strongest.
- **Documented** — stated in a changelog, design blog, or help center.
- **Observed** — you operated it and saw it happen. Note the date and platform.
- **Inferred** — your explanation of *why*. Useful, but it is a hypothesis, and it must wear the label.

Never upgrade a label because a claim feels true.

## Step 5: One recommendation, fitted to your project

End with a single recommendation, not a menu. Format:

> **Build:** [pattern], adapted as [specific changes for our constraints].
> **Borrowed from:** [reference] for [decision], [reference] for [decision].
> **Deliberately skipping:** [pattern] from [reference], because [our context differs].
> **Open risks:** [edge case nobody solved well], [evidence gap].

The "deliberately skipping" line is mandatory: it proves you evaluated fit, not collected features. If references disagree, let your context decide — never average them into a pattern neither would ship.

## Step 6: Hand it off as a prompt (optional)

When another agent will build it, compress the research into an executable brief:

```md
Build [component] for [user/job]. Follow [reference pattern] for [behavior], adapted: [constraints]. Required states: [list]. Keyboard: [path]. Touch: [targets/gestures]. Copy structure: [label/error/confirm pattern]. Do NOT implement: [skipped pattern] — [reason]. Edge cases to handle: [list]. Report which decisions you had to invent.
```

## Anti-patterns

- **Copying without context** — lifting a pattern whose constraints you do not share. Their scale, team, and users are not yours.
- **Screenshot-only research** — a gallery of pretty states with zero behavior. You have researched the photograph.
- **Invented claims** — "users expect X" with no label, no source, no observation. This is opinion in a trench coat.
- **Reference hoarding** — twelve tabs, no table, no recommendation. Collection is not research.
- **Averaging** — blending three patterns into one that satisfies nobody and matches no mental model.

## Rules for the agent using this skill

- Frame the question and constraints before naming any reference.
- Fill the whole table or mark cells "not tested" — never silently skip an axis.
- Label every claim's evidence; flag inferred claims in the recommendation.
- Recommend one pattern and name what you are skipping and why.

## Finish gate

- [ ] Question framed in one sentence, constraints included
- [ ] 4–6 references, including 1 outside the category and 1 open-source implementation
- [ ] Every reference evaluated on all six axes (or marked not tested)
- [ ] Every claim labeled: source / documented / observed / inferred
- [ ] Exactly one recommendation, fitted to this project's constraints
- [ ] "Deliberately skipping" line present, with a reason
- [ ] Open risks and evidence gaps stated, not hidden

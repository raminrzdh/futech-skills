---
name: design-to-code-handoff
description: Hand design work to an AI agent in a spec format it can execute, then verify the output instead of hoping. Use when sending screenshots/mockups to an agent, converting Figma designs to code, or when generated UI keeps drifting from the design.
---

# Design-to-code handoff

A screenshot shows an agent how a UI **looks**. It hides how it **behaves**: spacing rules, hover and focus states, breakpoints, empty and error states, what truncates and what wraps. So the agent guesses everything between the pixels — and the guess ships.

The fix is not a better screenshot. It is a handoff with two parts: **reference** (the picture) and **rules** (the source of truth), plus a verification loop that proves the output followed them.

## The handoff packet

Send these five things, every time:

1. **Reference** — screenshot or Figma frame, at a stated viewport size. Say what it is: "1440px desktop, populated state".
2. **Tokens** — the semantic token file (see `design-tokens-for-agents`), or at minimum the exact values for color, spacing, type, and radius used on this screen.
3. **Component constraint** — the closed list: "Use only these components: Button, Input, Select, Card, Dialog. If something is missing, stop and propose it — do not invent a variant."
4. **States** — for each interactive element: hover, focus-visible, active, disabled, loading; for data regions: empty, error, overflow/long-content behavior.
5. **Responsive rules** — what changes at each breakpoint: columns, stacking order, what hides, minimum sizes.

## Spec format an agent can execute

Write specs as decisions, not descriptions. A description can be interpreted; a decision can be checked.

**Bad:** "A clean settings page with a sidebar and form fields, modern look."

**Good:**

```md
## Settings page — spec
Viewport reference: 1440px, dark theme, populated state.
Layout: sidebar 260px (surface/raised), content max-width 720px, page padding space/8.
Sections: Profile, Notifications, Danger zone. Section gap space/10, heading text/title.
Fields: label text/caption above input, field gap space/4. Input height 40px, radius/md,
border/subtle, focus border/focus + 2px ring.
Toggle rows: label left, Switch right, row padding space/3 vertical, divider border/subtle.
Danger zone: border danger/border, button variant=destructive, requires confirm Dialog.
States: Save button disabled until dirty; loading spinner replaces label, width unchanged;
error text danger/text under field; empty avatar shows initials.
Responsive: <900px sidebar collapses to top bar; content padding space/4; rows stack.
Components allowed: Button, Input, Switch, Dialog, Avatar. Nothing else.
Tokens: semantic only, no hard-coded values.
```

Notice what this spec does: every number is checkable, every state is named, the component list is closed, and "modern look" appears nowhere.

## The build loop

1. **Agent restates the spec** — components it will use, tokens it will reference, states it will implement, and anything unspecified. Unspecified items get decided *before* code, in writing.
2. **Build one section first** (the hardest one), verify it, then continue. A wrong assumption caught in section one costs minutes; caught at the end, it costs the screen.
3. **No silent invention.** If the spec is silent, the agent proposes the smallest decision and marks it `PROPOSED:` in its report. You approve or correct; the decision then joins the spec.

## The verification loop

"Looks right" is not verification. Check, in this order:

1. **Token audit** — grep the output for hard-coded colors/spacing/radius. Count must be 0.
2. **State walk** — tab through every interactive element (focus visible?), hover each, disable each, trigger loading/empty/error. Screenshot each state.
3. **Content stress** — longest realistic name, empty list, 5-digit price, one-row table, RTL-length strings. Layout must not break or shift.
4. **Viewport sweep** — 360 / 768 / 1024 / 1440px. Check stacking order, hit areas (≥44px), and text measure.
5. **Side-by-side diff** — reference screenshot vs built screenshot at the same viewport. List differences; classify each as *spec gap* (fix the spec), *build error* (fix the code), or *intentional improvement* (update the reference).
6. **Invented-decision count** — how many decisions did the agent have to propose? That number is your handoff quality metric. It should fall every iteration.

## Feeding corrections back

Every correction you make in review is a spec bug until proven otherwise. Write it into the spec, the tokens, or the component rules — not just into the code. Otherwise the next screen, and the next agent, will make the same guess and you will make the same correction. Fix the system, not just the output.

## Finish gate

- [ ] Handoff included reference + tokens + closed component list + states + responsive rules
- [ ] Spec written as checkable decisions (numbers, named states), no mood words
- [ ] Agent restated the spec and flagged unspecified items before building
- [ ] Token audit: 0 hard-coded values
- [ ] All states walked and screenshotted (hover/focus/disabled/loading/empty/error)
- [ ] Content stress and viewport sweep passed
- [ ] Side-by-side diff classified; corrections written back into spec/system
- [ ] Invented-decision count reported

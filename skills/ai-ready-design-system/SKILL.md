---
name: ai-ready-design-system
description: Audit and fix a design system so an AI agent can build UI from it without inventing decisions. Use when AI-generated UI keeps guessing spacing, states, variants, or colors; when preparing tokens/components/docs for agents; or before asking an agent to build a new screen from an existing system.
---

# AI-ready design system

Most design systems were written for designers who could ask questions. Agents cannot ask — they fill every gap with a confident guess. Every guess in the output is a rule your system never wrote down.

This skill finds the gaps and closes them in the system, not in the prompt. A longer prompt is a patch that expires; a stated rule works for every future prompt, teammate, and agent.

## The audit: 12 checks

Run these against the actual token files, component code, and docs — not against intentions. For each check, answer with evidence (file + line) or mark it missing.

1. **Tokens named by job.** `surface/default`, `text/primary`, `action/primary`, `danger/background`. If a token is named by appearance (`blue-500`, `gray-200`), an agent cannot know where it belongs.
2. **Every state defined.** For each interactive component: hover, focus-visible, active, disabled, loading, plus empty and error for data components. A state that is not defined will be invented.
3. **Spacing scale is explicit.** One named scale (e.g. `space/1..8` = 4/8/12/16/24/32/48/64). If padding values appear that are not on the scale, the scale is decoration.
4. **Type scale is explicit.** Named sizes with weight and line-height (`text/title`, `text/body`, `text/caption`). No one-off font sizes in components.
5. **Component list is closed.** There is a written list of allowed components, and the instruction "use only these components" is part of the handoff. An open list means the agent invents a new button variant per screen.
6. **Variants have usage rules.** Not just "primary / secondary / ghost exist", but when each is allowed: one primary action per view, destructive actions never primary-colored, ghost only inside toolbars, etc.
7. **Dark mode is mapped.** Every semantic token has a dark value before an agent is asked to build a dark screen. Unmapped tokens get guessed, usually as a new gray.
8. **Breakpoints are stated.** What changes at mobile / tablet / desktop, in writing: columns, navigation pattern, what hides, what stacks.
9. **Examples beat descriptions.** One real usage example per component (code or screenshot of the component in a real screen) teaches more than three paragraphs.
10. **Forbidden patterns are listed.** Write down the bans: no new grays outside the palette, no nested cards, no purple-blue gradients, no icon tiles above every heading. Agents follow explicit bans far better than implied taste.
11. **Screenshot + rules travel together.** A screenshot is reference; tokens, states, and constraints are the source of truth. Never hand over one without the other.
12. **The settings-page test passes.** See below.

## The settings-page test

The fastest honest audit:

1. Pick a screen the system should handle easily — a settings page in dark mode is ideal: forms, toggles, destructive action, empty state, dense text.
2. Ask the agent to build it using **only** the system docs/tokens/components. No extra guidance, no corrections mid-build.
3. Count every decision it had to invent: a padding value, a focus ring, a gray, a button variant, an error style.
4. Each invented decision is a missing rule. Write the rule into the system (token, state, variant rule, or ban), then re-run.

A system is AI-ready when the count reaches zero on a screen it has never seen. Track the count over time; it is a better metric than "the output looked fine".

## Fixing, in priority order

Fix in this order — earlier fixes remove whole categories of guesses:

1. **Rename appearance tokens to job tokens** (keep old names as aliases during migration). This one change fixes dark mode, rebrands, and most color guessing.
2. **Define missing states** for the five most-used components first (button, input, select, card, dialog). Focus-visible is the one most often missing and most damaging to skip.
3. **Close the component list** and write variant usage rules.
4. **Publish the scales** (spacing, type, radius) as tokens, and delete off-scale values from components.
5. **Add one example per component** and the forbidden-patterns list.
6. **Map dark mode** for every semantic token.

## Rules for the agent using this skill

- Never invent a token, state, or variant silently. If the system does not define it, say so, propose the smallest addition, and mark it as proposed.
- Prefer the boring, system-consistent choice over the clever one. Consistency is the product.
- When output looks wrong, diagnose the missing rule before regenerating. Regenerating with the same gaps produces a different guess, not a fix.
- Report the invented-decision count after every build from the system.

## Finish gate

Before declaring a system (or a screen built from it) done, count:

- [ ] 0 appearance-named tokens used in new work
- [ ] 0 interactive components missing focus-visible or disabled states
- [ ] 0 spacing/type/radius values off the published scales
- [ ] 0 components used that are not on the closed list
- [ ] Dark mode renders with 0 unmapped tokens
- [ ] Settings-page test invented-decision count reported, target 0

Companion: the free one-page checklist version of this audit, "Is your design system AI-ready?", is posted in The Futech Telegram channel (https://t.me/dfutech).

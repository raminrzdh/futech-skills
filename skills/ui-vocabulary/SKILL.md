---
name: ui-vocabulary
description: Describe motion and interface behavior to an agent in precise, shared terms instead of vague adjectives. Use when a prompt says "smooth", "snappy", "premium", or "make it pop"; when reviewing generated UI and feedback keeps missing; or when writing specs, tickets, and design critiques an agent must execute.
---

# UI vocabulary

"Make it smoother" is not an instruction. It is a wish, and an agent will fulfill it with a different guess every time: a longer duration here, a bounce there, a blur nobody asked for. Precise words are compression — one correct term carries the easing, the timing, and the intent, and it survives being copied into the next prompt, ticket, and codebase.

The habit: replace every mood adjective with a named behavior, a number, and a reason.

## The core terms

| Term | Means | Use it when |
|---|---|---|
| **Ease-out** | Fast start, gentle landing | Entrances; anything responding to a tap |
| **Ease-in-out** | Slow–fast–slow | Elements moving across the screen |
| **Interruptible** | Motion can reverse mid-flight | Menus, drawers, accordions the user controls |
| **Choreography** | The order and overlap of movements | Several elements change at once |
| **Stagger** | Small delay between siblings (20–40ms) | Lists entering; cap the total delay |
| **Settle** | A beat of stillness after arrival | Before expecting the user to read or tap |
| **Affordance** | A visual cue that something is tappable | Buttons that look like labels, hidden gestures |
| **Feedback** | Immediate acknowledgment of input | Press states, toggles, submissions |
| **Origin** | Where motion appears to come from | Popovers should grow from their trigger |
| **Hierarchy** | What the eye reads first, second, third | Everything shouting at equal volume |
| **Density** | How much information per screen area | Marketing airy vs. tool dense — pick one |
| **Measure** | Line length for body text (45–75ch) | Paragraphs running full width |
| **Tabular numbers** | Digits with equal width | Timers, prices, tables that update |
| **Hit area** | The tappable region, not the glyph | 16px icons that are hard to tap |
| **Skeleton** | Placeholder with final dimensions | Loading states that must not shift layout |
| **Optimistic update** | Show success before the server confirms | Likes, toggles, sends — with rollback |
| **Empty state** | Designed "nothing here yet" | Lists, search results, first runs |

## Rewrite the prompt

The pattern: **vague adjective → named behavior + number + reason.**

- **Vague:** "Make the modal animation smoother and more premium."
  **Precise:** "Modal enters with ease-out, 220ms, scale 0.95→1 plus fade, origin at center. No bounce — this is a tool, not a toy. Interruptible if the user presses Escape mid-animation."
- **Vague:** "The list feels janky when it loads."
  **Precise:** "Reserve row height with skeletons so nothing shifts when data arrives. Stagger row entrances 30ms apart, cap total stagger at 240ms, then settle 300ms before enabling row taps."
- **Vague:** "Make the button pop more."
  **Precise:** "One primary action per view. Button uses `action/primary`, label is a verb, press feedback scale 0.97 in 120ms. Secondary actions become ghost buttons so hierarchy is unambiguous."
- **Vague:** "This dashboard feels cramped."
  **Precise:** "Density is the problem: group gaps 24px, item gaps 8px, measure capped at 65ch, secondary stats behind progressive disclosure."
- **Vague:** "Users don't notice the filter."
  **Precise:** "The filter lacks affordance: it reads as a label. Add a border, a chevron, and a 44px hit area; show active state with the accent hue, not bold text alone."

## Words that should trigger a rewrite

Placeholders, never final instructions: *smooth, snappy, premium, clean, modern, pop, minimal, delightful.* Catch one, ask: which behavior, which number, which reason?

- "Snappy" usually means: shorter duration, ease-out, feedback within 100ms, no stagger.
- "Premium" usually means: fewer elements, more space, one accent, restrained motion, measured contrast.
- "Clean" usually means: one type scale, aligned edges, group gaps larger than item gaps, no nested cards.
- "Delightful" usually means: one memorable moment, not animation everywhere.

## Critique format that agents can execute

Use three parts: **where, what term, what change.**

- Bad: "The header feels off."
- Good: "Header (where): hierarchy (term) — the logo, nav, and CTA have equal weight. Demote nav to secondary text, keep one primary CTA (change)."

The second version leaves nothing to guess — and lets a human disagree precisely, which is also progress.

## Rules for the agent using this skill

- When a request contains a mood adjective, translate it into named behavior + number + reason, show the translation, then build.
- Prefer the team's existing term over a perfect word nobody uses.
- Never use a term as decoration. If you write "choreography", specify the order. If you write "affordance", name the cue.
- Keep numbers attached to terms: durations, delays, sizes, ratios. A term without a number is a better-dressed guess.

## Finish gate

- [ ] 0 mood adjectives left untranslated in the spec or prompt
- [ ] Every motion described with easing, duration, and origin
- [ ] Every critique names where, which term, and what change
- [ ] Numbers attached to terms (ms, px, ch, ratios), not vibes
- [ ] One shared glossary: same word, same meaning, across the project

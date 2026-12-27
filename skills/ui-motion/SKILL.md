---
name: ui-motion
description: Decide when UI should animate and how — easing and duration tables, interruptible transitions, press feedback, reduced motion. Use when adding or reviewing animation/micro-interactions, or when motion feels slow, bouncy, or decorative.
---

# UI motion

Motion in an interface has two jobs: **explain a change** (where did this come from, where did it go) and **confirm an action** (yes, your tap registered). If an animation does neither, it is decoration taxing every interaction. Cut it.

## First question: should it animate at all?

- **Never animate keyboard-driven actions.** Command palettes, shortcuts, typing feedback: instant. Animation here feels like lag, because it is.
- **High-frequency actions** (hover states, tab switches used 50×/day): instant or ≤100ms. Delight decays; delay compounds.
- **State changes the user caused** (open, close, expand, reorder): animate — this is where motion explains.
- **System-initiated changes** (toast arrives, item updates): animate gently; the user did not cause it, so it must not steal focus.

## Easing

| Situation | Easing | Why |
|---|---|---|
| Entering (appears, opens) | ease-out | Fast start = responsive; gentle landing |
| Exiting (disappears, closes) | ease-out, shorter | Exits should be quieter than entrances |
| Moving on screen (reorder, drag settle) | ease-in-out | Accelerates and decelerates like a physical object |
| Anything | **never ease-in** | Slow start reads as unresponsive |
| Anything | **never bounce/elastic in product UI** | Overshoot is for toys and marketing pages, sparingly |

A good default curve: `cubic-bezier(0.22, 1, 0.36, 1)` (strong ease-out). Keep one or two curves for the whole product; a different curve per component is noise.

## Durations

| Element | Duration |
|---|---|
| Press feedback | 100–160ms |
| Tooltip / popover | 125–200ms |
| Dropdown / menu | 150–250ms |
| Modal / drawer | 200–500ms (distance-dependent) |
| Page-level transition | 250–400ms |
| Anything in product UI | **under 300ms** unless it travels far |

Rule of thumb: the more often it happens, the shorter it gets. If users wait for your animation, it is too long.

## Technique rules

- **Animate `transform` and `opacity` only.** Animating width/height/top/left triggers layout and janks on real devices.
- **Interruptible beats keyframed.** User-driven motion (menus, accordions, drawers) must reverse smoothly mid-flight. CSS transitions and spring libraries handle this; fixed keyframe animations restart and stutter.
- **Entrances start near the destination:** scale from 0.95 + opacity 0, or translate 4–8px. Never scale from 0 — nothing in the physical world grows from a point, and it reads as cartoonish.
- **Origin matters.** Menus and popovers scale/translate from their trigger, not from screen center. `transform-origin` is part of the design.
- **Exits are shorter and quieter** than entrances — roughly 60–75% of the entrance duration, less travel.
- **Stagger sparingly:** 20–40ms between items, cap the total. A 12-item list staggering at 60ms makes the last item arrive 720ms late.

## Press feedback

Every tappable element acknowledges the press: scale to ~0.96–0.97 (or a background shift for large surfaces) within 100–160ms, releasing on pointer-up. No feedback = the user taps again. Keep the scale subtle; 0.9 feels like a toy.

## Reduced motion

- Honor `prefers-reduced-motion: reduce`: replace travel/scale with opacity fades, or remove non-essential motion entirely.
- Reduced motion is not "no feedback": press states and focus changes still communicate, just without movement.
- Vestibular triggers to remove first: large-scale zooming, parallax, spinning, auto-playing carousels.

## Choreography

- One hero movement per moment. If the drawer slides, the backdrop fades, and the content staggers, sequence them — do not fire everything at full intensity simultaneously.
- Content settles before it is read: leave a beat (~200–400ms of stillness) after arrival before expecting attention.
- Layout shifts caused by loading content should be prevented (reserved space), not animated after the fact.

## Anti-patterns

- Bounce/elastic easing on menus, modals, or toasts
- Animating `height: auto` hacks that jump at the end
- Hover animations that move layout or shift neighboring elements
- Looping decorative animation next to text the user is reading
- Page transitions that delay content the user asked for
- Motion that cannot be interrupted (user clicks during animation, nothing responds)

## Finish gate

- [ ] Every animation explains a change or confirms an action — named in one sentence each
- [ ] No animation on keyboard-driven or high-frequency actions
- [ ] Entrances ease-out; no ease-in, no bounce anywhere
- [ ] Durations within the table; product UI under 300ms
- [ ] Only transform/opacity animated; user-driven motion interruptible
- [ ] Entrances from scale ≥0.95 / ≤8px travel, origin at the trigger
- [ ] Press feedback on every tappable element
- [ ] `prefers-reduced-motion` honored with fades replacing travel

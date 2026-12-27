---
name: break-your-ui
description: Stress-test UI with edge-case content and hunt layout shift before users do — long names, empty and error states, huge numbers, slow networks, font swaps, unreserved media. Use before shipping any screen, when a layout "looks fine" only with perfect sample data, or when pages jump while loading (CLS problems).
---

# Break your UI

Every interface looks good with the designer's sample data: short names, round numbers, fast network, everything present. Real users bring 40-character names, zero items, five-digit prices, missing avatars, and hotel Wi-Fi. This skill is a deliberate attempt to break the screen in the lab so it does not break in public.

Two hunts: hostile content, and layout shift.

## Hunt 1: hostile content

Feed the screen the worst realistic data, one category at a time:

- **Long:** 40+ character names, unbroken strings (URLs, emails), two-line button labels, headings that wrap to three lines.
- **Short and empty:** zero items, one item, empty search results, missing avatar/image, null fields, first-run state with no data.
- **Big and small numbers:** 0, 1, 9, 9,999, 1,000,000, negative values, decimals where integers were assumed, currencies with long symbols.
- **Many:** 200 list items, 12 tabs, 30 notifications — does it paginate, virtualize, or collapse?
- **States:** loading (slow, not instant), error with retry, partial data, permission denied, offline, stale data with a refresh failing.
- **Time:** dates across years, "in 3 weeks" vs timestamps, timezones, content older than the design assumed.
- **Language:** longest supported language (German, Finnish), RTL if supported, mixed-direction strings (English brand inside RTL text).

For each break, classify: **layout breaks** (overlap, overflow, unreachable action), **meaning breaks** (truncated value the user came for, ambiguous state), or **ugly but survivable**. Fix the first two; log the third. Truncation is a decision: it needs a reason and an escape (tooltip, expand, detail view).

## Hunt 2: layout shift

Layout shift is content moving after the user can see it — the button that jumps as the banner loads, the paragraph that reflows when the font swaps. It destroys trust and causes mis-taps. Measured as CLS; aim under 0.1, and zero shift for anything tappable.

Usual causes and fixes:

| Cause | Fix |
|---|---|
| Images without dimensions | `width`/`height` or `aspect-ratio` on every media element |
| Web font swap reflows text | `font-display: swap` with size-adjusted fallback (`size-adjust`), preload the primary font |
| Late banners, cookie bars, promos | Reserve the space, or overlay instead of pushing content |
| Skeleton smaller than real content | Skeletons match final dimensions exactly |
| Async lists, ads, embeds | Fixed-height containers; load into reserved slots |
| Scrollbar appearing | `scrollbar-gutter: stable` |
| Hover states changing size | Transform/opacity only; borders pre-allocated |

Test like a user on a bad connection: throttle to slow 4G, disable cache, reload, and watch — do not click — for three seconds. Anything that moves after first paint is a finding. Repeat with fonts blocked and images blocked; the layout should hold its shape.

## The break session, step by step

1. Pick the screen and its primary task. Write what "broken" means: task impossible, value hidden, or layout moved under a finger.
2. Run hostile content categories; screenshot every break.
3. Run the shift hunt throttled, fonts and images blocked.
4. Resize sweep: 360 / 768 / 1024 / 1440px, plus 200% text zoom. Keyboard-only pass: tab order, visible focus, no traps.
5. Fix in severity order: task-blocking, meaning-hiding, shifting, ugly. Re-run the exact case that broke; a fix without a re-test is a hope.
6. Turn repeat offenders into system rules (min/max widths, truncation policy, reserved-space components) so the next screen inherits them.

## Rules for the agent using this skill

- Never certify a screen using only the sample data it shipped with. State which hostile cases you ran.
- Report breaks with screenshots or measurements (shift amount, overflow pixels), not adjectives.
- A fix that hides content to save the layout must say what it hid.
- If a component cannot survive a category, say so and propose the system-level rule, not a one-off patch.

## Finish gate

- [ ] Long, empty, huge, many, error, and offline cases all rendered
- [ ] No overlap, unreachable action, or hidden primary value
- [ ] CLS under 0.1 throttled; zero shift on tappable elements
- [ ] All media dimensioned; skeletons match final size
- [ ] Font swap tested; fallback metrics adjusted
- [ ] 360px and 200% text zoom survive; keyboard pass clean
- [ ] Every break re-tested after its fix; repeat causes became rules

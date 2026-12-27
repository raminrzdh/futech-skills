# Before / after, one per skill

Short, concrete examples of what changes when each skill is applied. All examples are illustrative.

## ai-ready-design-system

**Before:** "Build a settings page in dark mode using our design system."
The agent invents: button padding (14px, off-scale), a focus ring (none — it forgot), two new grays for the dark surface, a destructive button in brand blue.

**After:** Same request, system audited first: tokens renamed by job, focus-visible defined, dark mapping complete, variant rule "destructive is never primary-colored" written down.
Invented decisions: **11 → 0**. The settings-page test count is reported with the build.

## anti-ui-slop

**Before:** "Modern landing page for our analytics tool."
Purple-blue gradient hero, "Introducing" badge, three icon-tile feature cards, invented logo strip. Could be any product.

**After:** Contract first — audience: solo founders at 7am on a phone; one job: prove the morning revenue number is trustworthy; reject: generic SaaS hero; winning element: one huge tabular revenue figure with yesterday's delta; one lime accent on near-black; real numbers, no invented logos.
Finish gate: 1 accent hue, 0 gradients, 0 nested cards, 0 invented stats.

## interface-polish

**Before:** Card radius 16px, image inside radius 16px, padding 16px — corners look pinched. Prices jitter as they update. Icon button is 32px and hard to tap. Heading ends with one orphaned word.

**After:** Outer radius 24px = inner 8px + 16px padding (concentric). `tabular-nums` on all figures. Hit area padded to 44px. `text-wrap: balance` on the heading. Same design, engineered feel.

## ui-motion

**Before:** Modal scales from 0 with a bounce, 450ms. Command palette fades in over 300ms. Buttons give no press feedback, so users double-tap.

**After:** Modal: scale 0.95 → 1 + fade, ease-out, 220ms, interruptible. Command palette: instant (keyboard-driven). Buttons: scale 0.97 press feedback in 120ms. `prefers-reduced-motion` swaps travel for fades.

## design-tokens-for-agents

**Before:** Components reference `blue-500`, `gray-200`, `gray-800`. Dark mode request → agent guesses which grays flip; rebrand → find-and-replace across 200 files.

**After:** Components reference `action/primary`, `border/subtle`, `surface/raised`. Dark mode is a remapping table; rebrand changes primitives only. Token leak count (primitive usage in components): **143 → 0**.

## design-to-code-handoff

**Before:** Screenshot + "build this, modern look."
Agent guesses spacing, states, breakpoints, empty state. Review becomes a list of corrections; next screen repeats them.

**After:** Screenshot + tokens + closed component list + named states + responsive rules, written as checkable decisions. Agent restates the spec, flags 2 unspecified items before coding, builds, then verification: token audit 0 hard-coded values, state walk screenshotted, diff classified. Corrections written back into the spec.

## ui-vocabulary

**Before:** "Make the modal smoother and more premium."
Agent adds a 450ms bounce and a blur. Next prompt, a different guess.

**After:** "Ease-out, 220ms, scale 0.95→1 plus fade, interruptible, no bounce — this is a tool."
Same result every time, in every codebase, because the words carry the numbers.

## prototyping-variants

**Before:** One dashboard mockup, three rounds of "make the logo bigger" feedback, no decision.

**After:** Safe grid vs. bold single-number vs. dense table, same data, scored on clarity, task speed (taps counted), and edge cases.
Merged outcome: safe layout, bold hero number, dense table — chosen by criteria, not volume.

## mobile-native-feel

**Before:** 32px icon buttons, footer cut off by browser chrome (`100vh`), iOS zooms on every input, sheet scrolls the page behind it.

**After:** 44px hit areas, `dvh` layout, 16px input text, safe-area padding, scroll contained in the sheet.
Same screens; the phone stops feeling like an afterthought.

## break-your-ui

**Before:** Settings page ships with sample data. First real user: 40-character name overlaps the toggle, avatar loads late and pushes Save under their thumb.

**After:** Hostile-content pass plus throttled shift hunt: truncation with escape, reserved avatar space, skeleton matching final size.
CLS 0.24 → 0.02, zero shift on tappable elements.

## learn-taste

**Before:** "Less spacing" corrected in four separate sessions; every new screen starts sparse again.

**After:** One rule in `TASTE.md`: "Product screens are dense: group gap 24px, item gap 8px. Why: users scan 50+ rows daily."
Agent cites the rule on delivery; the correction never needs repeating.

## ui-research

**Before:** Team debates a command palette from memory for a week; agent builds the average of three half-remembered products. Keyboard path breaks on escape, empty state says "No results" with no recovery, focus never returns to the trigger.

**After:** Five references compared on the same axes (states, keyboard, touch, motion, copy, edge cases), one from outside the category, one open-source implementation read in source. Claims labeled observed vs inferred.
One recommendation, with a "deliberately skipping" line — and the edge cases were known before the first line of code.

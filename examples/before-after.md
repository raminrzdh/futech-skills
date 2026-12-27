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

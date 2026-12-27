---
name: mobile-native-feel
description: Make web UI on phones feel native instead of like a shrunk desktop page — touch targets, safe areas, sheets and gestures, scroll behavior, tap feedback, input zoom, viewport units. Use when building or reviewing any mobile web screen, PWA, or responsive layout that will mostly be used one-handed on a phone.
---

# Mobile native feel

Users forgive a mobile web app many things, but not the feeling that it was designed for a mouse and squeezed. Native feel is a set of small, physical details: targets your thumb can hit, edges that respect the hardware, motion that follows your finger, and inputs that do not hijack the screen. Each one is checkable.

## Thumb first

- **Hit areas at least 44×44px**, even when the icon is 16px. Grow padding, not the glyph. Adjacent targets need visible separation.
- **Primary actions in thumb reach:** bottom half of the screen for the main action, especially in flows (checkout, compose, confirm). Top corners are for rare, destructive, or dismiss actions.
- **Whole rows are targets** when they navigate. A chevron-only target is a desktop habit.
- **No hover-dependent meaning.** If information or actions appear on hover, they do not exist on a phone. Reveal on tap, or always show.

## Respect the hardware

- **Safe areas:** pad for notch, home indicator, and rounded corners with `env(safe-area-inset-*)`. Bottom bars and sheets need bottom inset padding or they collide with the home indicator.
- **Viewport units:** use `dvh`/`svh`, not `100vh`, for full-height layouts. Mobile browser chrome expands and collapses; `100vh` causes jumps and cut-off footers. Test with chrome visible and hidden.
- **Input zoom:** form text under 16px makes iOS Safari zoom on focus and not zoom back. Set input font-size to at least 16px, or accept the zoom as a bug you chose.
- **Tap highlight and callouts:** remove the gray tap flash (`-webkit-tap-highlight-color: transparent`) and replace it with your own press feedback; disable long-press callouts on controls (`-webkit-touch-callout: none`) where they make no sense.

## Sheets, gestures, and scroll

- **Bottom sheets** for contextual actions and short forms; full screens for tasks. A sheet should be dismissible by swipe-down, backdrop tap, and a visible close affordance — all three.
- **Motion follows the finger.** Draggable surfaces track the touch 1:1, then settle with ease-out based on velocity. A sheet that animates on its own schedule while your finger is down feels broken.
- **Scroll containment:** when a sheet or modal is open, background must not scroll (`overscroll-behavior: contain` on the sheet, lock body scroll). Scroll chaining is the fastest way to feel non-native.
- **Momentum and bounce:** let the platform do it. Do not fake scroll physics in JavaScript; use native overflow scrolling with `scroll-snap` where paging is intended.
- **Pull-to-refresh and swipe actions** only where users expect them (feeds, lists) and never as the only path to an action — always provide a visible alternative for discoverability and accessibility.

## Feedback that confirms

- Every tap acknowledges within ~100ms: scale 0.97, background shift, or both. No feedback means double-taps and duplicate submissions.
- Loading states preserve layout (skeletons with final dimensions). A spinner that collapses the page reads as a crash on mobile.
- Success and error feedback where the eyes already are — near the action or as a toast above the bottom bar, not top-of-screen banners the thumb just covered.
- Respect `prefers-reduced-motion`: fades replace travel and scale.

## Layout that survives real phones

- Test at 360px wide with the largest system font size, not only at your design width. Long words, German-length labels, and 200% text scaling are the real stress test.
- Sticky headers/footers must not eat the screen: cap their height, and make sure focused inputs scroll into view above the keyboard.
- Tables become cards or horizontally scrollable regions with a visible affordance — never five columns crushed into 360px.
- Images and media reserve aspect-ratio space so the page does not jump while loading on slow connections.

## Rules for the agent using this skill

- Check every interactive element's hit area numerically; report the smallest target you found.
- Never ship `100vh` full-height layouts or sub-16px input text without flagging the consequence.
- Any gesture-only action must ship with a visible alternative.
- Verify safe-area padding on every fixed or bottom-anchored element.

## Finish gate

- [ ] All touch targets ≥ 44px; primary action in thumb reach
- [ ] Safe-area insets applied to fixed bars, sheets, and footers
- [ ] `dvh`/`svh` used; no `100vh` jump with browser chrome
- [ ] Input font-size ≥ 16px; no focus zoom surprise
- [ ] Sheets: swipe, backdrop, and close button all dismiss
- [ ] Background scroll locked; no scroll chaining from sheets
- [ ] Press feedback ≤100ms on every tappable element
- [ ] Tested at 360px, large text, keyboard open, slow network

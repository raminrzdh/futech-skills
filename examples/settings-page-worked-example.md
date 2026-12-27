# Worked example: the settings-page test, end to end

One screen, all six skills. This is the exact exercise behind The Futech checklist "Is your design system AI-ready?".

## 1. The test (ai-ready-design-system)

Prompt given to the agent, with only the existing system docs attached:

> Build a settings page in dark mode using only our design system: profile section, notification toggles, danger zone with account deletion.

First run invented-decision count: **11**

| # | Invented decision | Missing rule |
|---|---|---|
| 1 | Button padding 14px | Spacing scale not published as tokens |
| 2 | No focus ring on inputs | Focus-visible state undefined |
| 3 | Dark surface `#1a1a1a` | Dark mapping incomplete |
| 4 | Divider gray `#333` | `border/subtle` had no dark value |
| 5 | Delete button in brand blue | No variant usage rules |
| 6 | Toggle on-state color | Component state not defined |
| 7 | Section heading 20px | Type scale not tokenized |
| 8 | Card radius = inner radius | No radius scale / concentric rule |
| 9 | Empty avatar: gray circle | Empty state undefined |
| 10 | Sidebar behavior on mobile | Breakpoints not stated |
| 11 | Save button always enabled | Dirty/disabled rule missing |

## 2. Fixes applied to the system (not the prompt)

- Tokens renamed by job; dark values mapped for every semantic token (**design-tokens-for-agents**).
- Focus-visible, disabled, and loading states defined for Button, Input, Switch.
- Variant rule written: "One primary action per view. Destructive actions use `danger/*`, never `action/primary`."
- Spacing, type, and radius scales published as tokens; off-scale values removed from components.
- Breakpoint rule: below 900px the sidebar becomes a top bar; content padding drops to `space/4`.
- Empty avatar: initials on `surface/raised`.

## 3. The handoff (design-to-code-handoff)

Second run used a spec packet: reference screenshot at 1440px dark, token file, closed component list (Button, Input, Switch, Dialog, Avatar), named states, responsive rules. The agent restated the spec and flagged one unspecified item — confirm-dialog copy — before building.

## 4. Polish and motion passes

- **interface-polish:** concentric radius on cards (outer 24 = inner 8 + padding 16), tabular numbers on the usage stats, 44px toggle hit areas, balanced heading wraps, measured contrast (secondary text on dark surface: 4.6:1).

- **ui-motion:** dialog enters scale 0.95 → 1, ease-out, 220ms, interruptible; toggle thumb 160ms ease-in-out; press feedback scale 0.97; reduced-motion swaps travel for fades; keyboard shortcuts instant.

- **anti-ui-slop:** contract — audience: an admin changing notification settings between meetings; one job: change a setting and trust it saved; reject: dashboard-template chrome; winning element: the save state, always visible. Finish gate: 1 accent hue, 0 gradients, 0 nested cards, 0 invented content.

## 5. Verification

- Token audit: 0 hard-coded values.
- State walk: hover / focus / disabled / loading / empty / error screenshotted.
- Content stress: 40-character name, empty avatar, long email — no layout break.
- Viewport sweep: 360 / 768 / 1024 / 1440 — stacking order correct, hit areas ≥44px.
- Invented-decision count, second run: **0** (one flagged item decided in the spec before building).

## The lesson

Nothing about the prompt got longer. The system learned to state its rules — and every future screen, teammate, and agent inherits that. Fix the system, not just the output.

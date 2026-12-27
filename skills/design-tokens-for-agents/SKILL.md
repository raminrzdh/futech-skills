---
name: design-tokens-for-agents
description: Name and structure design tokens so agents (and humans) can resolve them without guessing — semantic layers, job-based naming, dark-mode mapping, token file formats. Use when creating/refactoring tokens, adding dark mode, rebranding, or when AI output invents colors and values.
---

# Design tokens for agents

`blue-500` is a value. `action/primary` is a decision. Agents — and new teammates — can only use decisions. When a system hands over values, every usage becomes a guess, and guesses compound into 40 shades of gray.

## The three layers

Keep three layers, and let each layer only reference the one below it:

1. **Primitive** — raw values, named by appearance. Never used directly in components.
   `color/blue/500 = #2563EB`, `space/4 = 16px`
2. **Semantic** — named by job. This is what components and agents use.
   `action/primary = {color/blue/500}`, `surface/default`, `text/primary`, `border/subtle`
3. **Component** (optional, for complex systems) — named by component part.
   `button/primary/background = {action/primary}`

The test: a rebrand changes primitives; a dark mode remaps semantics; components never change. If a rebrand requires editing components, the layers leaked.

## Naming grammar

`category / role / variant / state` — read left to right, general to specific:

- `surface/default`, `surface/raised`, `surface/overlay`
- `text/primary`, `text/secondary`, `text/disabled`, `text/on-action`
- `action/primary`, `action/primary/hover`, `action/primary/active`, `action/primary/disabled`
- `danger/background`, `danger/text`, `danger/border`
- `border/default`, `border/subtle`, `border/focus`

Rules:

- Name by **job**, never by appearance, in semantic and component layers.
- State is a suffix, always in the same position.
- If two tokens have the same value today but different jobs, they are two tokens. Values converge and diverge; jobs persist.
- Avoid `light`/`dark` in semantic names — that is the theme's job, not the token's.

## Dark mode is a mapping, not a palette

Dark mode = the same semantic tokens, remapped to different primitives:

| Semantic token | Light | Dark |
|---|---|---|
| `surface/default` | `neutral/50` | `neutral/950` |
| `surface/raised` | `white` | `neutral/900` |
| `text/primary` | `neutral/900` | `neutral/50` |
| `text/secondary` | `neutral/600` | `neutral/400` |
| `border/subtle` | `neutral/200` | `neutral/800` |
| `action/primary` | `blue/600` | `blue/500` |

- Every semantic token must have a value in **every** theme. An unmapped token is a guess waiting to happen — usually a new gray invented at 2am by an agent.
- Elevation flips in dark mode: raised surfaces get *lighter*, shadows get weaker.
- Check contrast per theme with measurements, not by eye. Secondary text is the usual failure.

## Scales are tokens too

Spacing, type, radius, and shadow belong in the same system:

```json
{
  "space": { "1": "4px", "2": "8px", "3": "12px", "4": "16px", "6": "24px", "8": "32px" },
  "radius": { "sm": "6px", "md": "10px", "lg": "16px", "xl": "24px" },
  "text": {
    "title": { "size": "24px", "weight": 650, "lineHeight": 1.2 },
    "body":  { "size": "16px", "weight": 400, "lineHeight": 1.55 },
    "caption": { "size": "13px", "weight": 500, "lineHeight": 1.4 }
  }
}
```

Off-scale values in components (13px padding, 15px text) are token leaks. Grep for them; the count should trend to zero.

## File format an agent can execute

Prefer a format that is boring, diffable, and documented in the repo. W3C Design Tokens format or plain CSS variables both work — what matters is that references are explicit and themes are complete:

```css
:root {
  --surface-default: #FAFAF9;
  --text-primary: #1C1917;
  --action-primary: #2563EB;
  --action-primary-hover: #1D4ED8;
  --border-subtle: #E7E5E4;
}
[data-theme="dark"] {
  --surface-default: #0C0A09;
  --text-primary: #FAFAF9;
  --action-primary: #3B82F6;
  --action-primary-hover: #60A5FA;
  --border-subtle: #292524;
}
```

Ship a short `TOKENS.md` next to the files: the naming grammar, the layer rule, how to add a token, and the ban list ("never use primitives in components; never invent a value — propose a token").

## Migration without a big bang

1. Introduce semantic tokens alongside existing appearance tokens.
2. Alias old names to new ones so nothing breaks.
3. Migrate components screen by screen, starting with the most reused.
4. Add a lint/grep check: appearance-token usage in components fails CI.
5. Delete primitives that no semantic token references.

## Rules for the agent using this skill

- Never hard-code a color/spacing/radius value in a component. If no token fits, propose one by job name and flag it.
- Never reference a primitive token from a component.
- When adding a semantic token, add it to **all** themes in the same change.
- Report token leaks found (off-scale values, primitive usage) as a count.

## Finish gate

- [ ] 0 primitive tokens referenced from components
- [ ] 0 semantic tokens named by appearance
- [ ] Every semantic token mapped in every theme
- [ ] Contrast measured per theme (body ≥ 4.5:1)
- [ ] Spacing/type/radius scales published as tokens; off-scale values counted, trending to 0
- [ ] `TOKENS.md` documents grammar, layers, and how to add a token

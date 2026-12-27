# futech-skills

**Practical agent skills for designers and developers who build UI with AI — without the generic AI slop.**

Every guess your agent makes is a rule you never wrote down. These skills write the rules down: how to make a design system an agent can actually follow, how to reject the default purple-gradient template, how to polish the last 4 pixels, and how to hand work to an agent so the output is verifiable instead of hopeful.

Maintained by [The Futech](https://www.instagram.com/dfutech) — practical design engineering for the AI era.

## The skills

| Skill | What it does | Use it when |
|---|---|---|
| [`ai-ready-design-system`](skills/ai-ready-design-system/SKILL.md) | Audits and fixes a design system so an agent can build from it without inventing decisions | Your AI output keeps inventing spacing, states, and variants |
| [`anti-ui-slop`](skills/anti-ui-slop/SKILL.md) | A design contract + finish gate that rejects generic AI defaults before and after generation | The result "looks like every AI landing page" |
| [`interface-polish`](skills/interface-polish/SKILL.md) | The small details that separate shipped from almost: concentric radius, optical alignment, tabular numbers, hit areas | The UI works but feels slightly off |
| [`ui-motion`](skills/ui-motion/SKILL.md) | When to animate, easing/duration tables, interruptible transitions, reduced motion | Motion feels slow, bouncy, or decorative |
| [`design-tokens-for-agents`](skills/design-tokens-for-agents/SKILL.md) | Token naming, semantic layers, and dark-mode mapping an agent can resolve without guessing | Dark mode breaks, or a rebrand touches 200 files |
| [`design-to-code-handoff`](skills/design-to-code-handoff/SKILL.md) | A spec format an agent can execute, plus a verification loop that proves it did | You are sending screenshots and hoping |
| [`ui-vocabulary`](skills/ui-vocabulary/SKILL.md) | Precise words for motion and behavior, so prompts stop being wishes | Feedback says "smoother" and the output guesses differently every time |
| [`prototyping-variants`](skills/prototyping-variants/SKILL.md) | Three deliberate variants compared against stated criteria | The team is debating options in the abstract |
| [`mobile-native-feel`](skills/mobile-native-feel/SKILL.md) | Touch targets, safe areas, sheets, scroll and input behavior that feel native | The mobile web app feels like a shrunk desktop page |
| [`break-your-ui`](skills/break-your-ui/SKILL.md) | Hostile-content stress tests plus layout-shift (CLS) hunting | It only looks right with perfect sample data, or the page jumps while loading |
| [`learn-taste`](skills/learn-taste/SKILL.md) | Turn repeated corrections into durable rules agents follow next session | You keep giving the same feedback every time |
| [`ui-research`](skills/ui-research/SKILL.md) | Compare how strong products solve a UI problem, label the evidence, recommend one fitted pattern | You are about to invent a component the industry already debugged |

Each skill is a single `SKILL.md` file: rules, checklists, good/bad examples, and a finish gate. No dependencies, no scripts to run, no accounts.

## Install

### Claude Code

Copy the skills you want into your project (or your user skills folder):

```bash
git clone https://github.com/raminrzdh/futech-skills.git
mkdir -p .claude/skills
cp -r futech-skills/skills/* .claude/skills/
```

Then just ask, for example: *"Audit our design system with the ai-ready-design-system skill before you build the settings page."*

### Codex / other agents that read `AGENTS.md`

Copy `skills/` into your repo and reference the relevant file from `AGENTS.md`:

```md
Before building or restyling UI, read skills/anti-ui-slop/SKILL.md and
skills/interface-polish/SKILL.md and follow their finish gates.
```

### Cursor

Copy `skills/` into your repo and add a rule pointing at the skills you use, or paste a skill's contents into `.cursor/rules/` as an `.mdc` file with the same frontmatter description as the trigger.

### Any other agent

These are plain Markdown. Paste a skill into your system prompt, project instructions, or the conversation. The frontmatter `description` tells the agent when the skill applies; the body is written to be followed step by step.

## Usage examples

**Stop the guessing**

> Read `skills/ai-ready-design-system/SKILL.md`. Audit our tokens and components, list every decision you would have to invent to build a settings page in dark mode, then fix the system docs — not the prompt.

**Kill the template look**

> Read `skills/anti-ui-slop/SKILL.md`. Write the design contract for this landing page first: audience, one job, the default pattern we are rejecting. Then build it and run the finish gate counts before you show me.

**Polish pass**

> Read `skills/interface-polish/SKILL.md` and `skills/ui-motion/SKILL.md`. Do a polish pass on the checkout flow: radius, alignment, numbers, hit areas, press feedback. Report what you changed and why.

**Handoff that verifies**

> Read `skills/design-to-code-handoff/SKILL.md`. Turn this screenshot plus our tokens into an executable spec, build it, then run the verification loop and show me the diffs.

See [`examples/`](examples/) for worked before/after examples for every skill.

## Philosophy

1. **Fix the system, not just the prompt.** A longer prompt is a patch. A system that states its rules works for every future prompt, teammate, and agent.
2. **Screenshot = reference. Rules = source of truth.** A picture shows how it looks, never how it behaves.
3. **One winning element.** If everything shouts, nothing wins.
4. **Count before you ship.** Taste is real, but a finish gate with numbers (accent hues, radius scale, states defined) catches what vibes miss.
5. **Motion is feedback, not decoration.** If it does not explain a change or confirm an action, cut it.

## Credits and inspiration

These skills are original writing, distilled from principles in work we admire and use. Go read the sources — they go deeper:

- [ThinkUI](https://thinkui.xyz) — real-product UI references and anti-slop thinking for coding agents
- [Anti UI Slop / UIZZE](https://uizze.com) — design contracts and finish gates
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx — art direction instead of defaults
- [Emil Design Engineering](https://github.com/emilkowalski/skills) and [AI Skills for UI](https://aiforui.dev/skills) by Emil Kowalski — motion and micro-interaction craft
- [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills) — accessibility and interface rules at scale
- [Impeccable](https://impeccable.style) — typography, color, and anti-pattern references
- [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better) by Jakub Krehel — the polish details

## Follow The Futech

One useful idea at a time, in English:

- Instagram: [@dfutech](https://www.instagram.com/dfutech)
- X: [@thefutech](https://x.com/thefutech)
- Telegram: [@dfutech](https://t.me/dfutech)
- YouTube: [@dfutech](https://www.youtube.com/@dfutech)

Free companion checklist: **"Is your design system AI-ready?"** — posted in the Telegram channel.

## Contributing

Issues and pull requests are welcome. A good contribution is specific: a rule with a reason, an example with a before/after, or a finish-gate count that catches a real failure. Generic advice ("make it pop") will be closed with love.

## License

[MIT](LICENSE) © The Futech. Use them in commercial work, fork them, adapt them to your system — attribution appreciated, not required beyond the license notice.

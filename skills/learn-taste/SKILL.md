---
name: learn-taste
description: Turn a user's design corrections into durable rules an agent actually follows next time, instead of re-learning the same preferences every session. Use when the same feedback repeats ("too much spacing", "never gradients"), when starting work with a new designer or team, or when maintaining a project taste/rules file for agents.
---

# Learn taste

Every correction you give an agent twice is a rule you failed to write down once. "Less spacing." "Never use gradients." "Buttons are verbs." Said in chat, these evaporate at the end of the session. Written as rules with reasons, they compound: the agent starts each task already knowing how this team designs.

This skill is the loop: capture the correction, decide its scope, write it so it can be followed and checked, and prune it when it stops earning its place.

## Capture: correction → candidate rule

When feedback arrives, extract four parts before acting on it:

1. **The observation:** what was wrong, concretely ("card padding 32px made the list feel sparse").
2. **The preference:** the direction ("denser lists").
3. **The reason, if given:** ("our users scan 50 rows a day").
4. **The scope guess:** this screen, this product, or everything?

If the reason is missing, ask once — or infer it and mark it inferred. A rule without a reason cannot be applied to a new situation; it can only be obeyed literally, which eventually produces absurd results.

## Generalize or keep specific?

The most important decision. Generalize too far and the rule fights legitimate exceptions; keep it too narrow and it never fires again.

- **Generalize** when the reason is about users, brand, or physics: "hit areas ≥44px because thumbs", "one primary action per view because hierarchy", "no bounce in product UI because it reads as toy".
- **Keep specific** when the reason is local: "the pricing page hero stays centered for the campaign", "this client's legal footer text is verbatim". Mark it with its boundary so it does not leak.
- **Wait for a second occurrence** when unsure. One correction is an event; two is a pattern. Note it as a candidate, promote on repeat.

Test: same correction on a different screen next month? Then it is a rule. If you would shrug, apply it and let it go.

## Write rules that can be followed and checked

A taste file agents respect looks like this:

```md
## Rules
- Density: product screens are dense tools. Group gap 24px, item gap 8px. Marketing pages may breathe; dashboards may not. Why: users scan 50+ rows daily. (2026-12, dashboard redesign)
- Motion: ease-out entrances, under 300ms, never bounce. Why: bounce reads as toy in a finance product.
- Copy: buttons are verbs ("Save changes", not "Submit"). Why: users scan actions, not labels.
- Never: purple-blue gradients, icon tiles above headings, invented statistics. Why: generic AI template signals.
```

Format rules:

- **Imperative + number where possible.** "Less spacing" fails; "group gap 24, item gap 8" can be followed and audited.
- **Reason attached.** The why is what lets the agent handle the case you did not foresee.
- **Dated and sourced.** When it was decided and in what context, so future-you can judge if it still holds.
- **Bans are first-class.** "Never X" is often the highest-value rule in the file; agents follow explicit bans well.
- **One file, findable.** `TASTE.md` or a section in `AGENTS.md`, referenced from the project instructions so every session loads it.

## Apply, then verify it stuck

Writing the rule is half the loop. On the next relevant task:

1. Agent reads the taste file before designing, and cites the rules it applied in its delivery ("dense list per TASTE.md density rule").
2. If a rule conflicts with the current request, the agent surfaces the conflict instead of silently obeying either side: "TASTE.md says never bounce; this brief asks for playful motion — which wins?"
3. If the user overrides a rule twice, the rule is wrong or stale. Update it in the same session, with the new reason.

## Prune, or the file becomes noise

A taste file that only grows becomes a wall of contradictions agents skim and ignore.

- Review quarterly or after major redesigns. Delete rules nobody can explain; merge duplicates; resolve contradictions explicitly.
- Keep it short enough to read in two minutes. If it needs a table of contents, split product rules from brand rules.
- Stale rules are worse than missing rules: they produce confident, wrong output with a citation.

## Rules for the agent using this skill

- When corrected, fix the work and propose the rule in the same reply: observation, preference, reason, scope. Let the user confirm scope.
- Never silently generalize a one-off preference into a global rule.
- Cite applied rules by name; flag conflicts instead of picking sides.
- Treat the taste file as the user's property: suggest edits, show diffs, never rewrite it unilaterally.

## Finish gate

- [ ] Every repeated correction exists as a written rule with a reason
- [ ] Each rule is imperative, numbered where possible, dated, scoped
- [ ] General vs. specific decided by the reason, not by enthusiasm
- [ ] Taste file is referenced from project instructions and loaded
- [ ] Conflicts surfaced to the user, never resolved silently
- [ ] File reviewed and pruned; no rule nobody can explain

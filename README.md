# agent-starter

A small set of rules, docs and skills that makes coding agents more dependable. Plain Markdown, with no dependencies.

```
AGENTS.md                 rules, loaded every session
CLAUDE.md                 points Claude Code at AGENTS.md
docs/decisions.md         technical choices already made
docs/not-doing.md         ideas already turned down
docs/features/            one short contract per feature
skills/
  acceptance-criteria/        before building: what must be true
  verify-acceptance/          after building: prove it
  release-check/              before production: evidence checklist
  promote-durable-knowledge/  at close: one home per lasting fact
```

## Set up

1. Copy the files into your project. If it already has an `AGENTS.md`, merge by hand.
2. Fill in "Project facts" in `AGENTS.md` and delete rules that don't fit.
3. Connect your tool:
   - **Reads `AGENTS.md`:** nothing to do.
   - **Reads another instruction file:** make that file point to `AGENTS.md`, or paste the content in.
   - **Supports skills:** copy or link `skills/*` into its skills folder.
   - **No skills support:** the agent opens `skills/<name>/SKILL.md` when `AGENTS.md` tells it to.
4. Test it: in a fresh session ask, "What do you do before a behavior change, and where do you record a decision?" It should name `acceptance-criteria` and `docs/decisions.md`.

## The loop

Write the contract → build → verify each criterion → release check → move lasting facts to their homes.

When a mistake repeats, add a test, hook or script before adding another rule. `AGENTS.md` works best short.

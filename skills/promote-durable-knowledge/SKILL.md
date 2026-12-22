---
name: promote-durable-knowledge
description: >
  At the close of an issue, decide which findings must outlive the session and
  send each to its one home: code or tests, the feature contract, the owning
  document under docs/, the decision files, the project instruction file, or a
  backlog item. Not a session
  summary; most of a session is discarded. Review-only unless asked to apply.
---

# Promote durable knowledge

Conversations are working memory. Durable knowledge lives in canonical artifacts; everything else disappears.

**Project conventions.** The project's instruction file (`AGENTS.md` or `CLAUDE.md`) overrides the defaults used here: contracts in `docs/features/`, contract shape in `docs/features/README.md`, run records in `qa-artifacts/validation/`, future work in the project's backlog. Without such a file, use the defaults and say so.

## Steps

1. **Inspect** the contract, diff, tests, review findings, decisions made during implementation, surprises from external systems and deferred work. Trust repository evidence over conversation summaries.
2. **Route each finding** to exactly one home:
   - **Code or tests** when they already encode it (a regression test, a deterministic mapping). Do not restate behavior in prose.
   - **Feature contract** for durable behavior of this feature: rules, authorization, state transitions, accepted decisions.
   - **Owning document under `docs/`** (architecture, business rules, data model, testing) for a boundary or rule that changed, updated once per issue.
   - **Decision files** (`docs/decisions.md`, `docs/not-doing.md`) for a choice a person made that applies beyond one feature. Record their words and the date. A choice that only affects one feature stays in its contract.
   - **Project instruction file** (`AGENTS.md` or `CLAUDE.md`) only for a short repository-wide rule that will steer several future tasks. One-off facts and task history never go there.
   - **Backlog item** for future work: deferred improvements, bugs outside scope, open questions, follow-ups.
   - **Agent memory**, if the tool has it, only for personal preferences and pointers to the homes above. Never copy a decision or rule into memory; the copy goes stale.
   - **Nowhere** for debugging transcripts, failed attempts, tool chatter and anything already in code.
3. **Check the target** before writing: replace stale text instead of adding a second version, and flag a conflict between intended and implemented behavior instead of documenting the implementation as the rule.
4. **Threshold:** keep a fact only if another engineer will need it, cannot infer it from code, it stays true beyond this task, and forgetting it could cause a wrong implementation. Prefer one concise rule over a paragraph.

## Output

For each home: the update needed or `none`, with the target and the proposed text. Then one status: **READY TO ARCHIVE**, **READY AFTER PROMOTION** (list the updates), or **NOT READY** (name the unresolved decision).

In apply mode, make only the listed updates, keep them minimal, run formatting and show the diff.

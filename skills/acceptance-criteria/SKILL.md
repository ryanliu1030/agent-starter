---
name: acceptance-criteria
description: >
  Turn a requested change into a short, testable behavioral contract in
  the project's contract file (default docs/features/<ticket-or-feature>.md)
  before implementation. Use for any
  non-trivial behavioral change or bug fix whose criteria are missing or weak.
  Defines WHAT must be observably true, not HOW to build it. Skip for copy,
  formatting, mechanical refactors and dependency maintenance with no intended
  behavior change.
---

# Acceptance criteria

Answer one question: what must be observably true for this work to be correct?

**Project conventions.** The project's instruction file (`AGENTS.md` or `CLAUDE.md`) overrides the defaults used here: contracts in `docs/features/`, contract shape in `docs/features/README.md`, run records in `qa-artifacts/validation/`, future work in the project's backlog. Without such a file, use the defaults and say so.

## Steps

1. **Inspect first:** the request or work item, the existing contract (update it; never create a competing one), the code and tests it touches, and the project's instruction file. Current behavior is evidence, not the requirement.
   If the requester already said what they will check first, quote it as the criterion marked **First check**. If they are present and have not said, ask: "When you open it, what's the first thing you'll check?" In unattended runs, skip the question and write "First check: not asked (unattended)".
2. **Write the contract** in the project's contract shape (default: Intent, Acceptance Criteria, Constraints / Decisions, Implementation Plan (`Not yet defined` until planned) and Verification (`Not yet verified`)). Put `Audience: customer` or `Audience: internal` under the Risk line. Stay under the size cap.
3. **Criteria:** at most 20, each `### AC-n — <behavior>` with GIVEN / WHEN / THEN, a clear PASS or FAIL reading and no implementation detail. Cover only what applies: happy path, validation, authorization, state, boundaries, failure, retry and idempotency, concurrency, data integrity, compatibility, visibility. HIGH-risk flows (money, orders, inventory, auth, external writes, migrations, irreversible actions, sensitive data) need failure-path criteria. A bug fix gets the reproduction, the expected behavior and the regression condition. Work a customer or end user will touch (a customer, an employee, an admin) also gets **First-time use**: GIVEN someone who has never seen it and only knows their goal WHEN they try the main task THEN they finish it without being told how.
4. **Decisions:** resolve ordinary engineering choices and obvious defaults yourself and record them as approved. Put real business questions in Constraints / Decisions as `[NEEDS DECISION]` lines with options and a recommendation, naming the criteria they block. Never encode a guess as required behavior.
5. **Ripple check:** in Constraints / Decisions, write a `Ripple:` list of what else shows, uses or depends on the thing being changed (other pages, shared components, other deployments or demos, data, jobs, docs). Say whether each item changes and give each changed item a criterion.
6. **Quality pass:** delete criteria that are vague ("handles errors gracefully"), duplicated, unneeded or out of proportion to the risk.

## Output

- Target path and risk: LOW, MEDIUM or HIGH.
- Decisions needed, or `None`.
- Suggested tests: unit, integration, E2E, manual.
- Readiness, exactly one: **READY**; **READY WITH ASSUMPTIONS** (list them; a material assumption needs the user's approval); **NOT READY** (name the gates and the criteria they block). Unrelated open decisions do not block an independent slice.

Do not implement unless asked.

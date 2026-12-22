---
name: verify-acceptance
description: >
  Verify that an implementation satisfies its contract (default
  docs/features/<ticket-or-feature>.md): one PASS, FAIL or UNVERIFIED per
  criterion with concrete evidence, written into the contract's Verification
  matrix. Use once per issue after implementation, and whenever someone asks
  whether a branch meets its criteria. Verification only: no code fixes or
  requirement changes unless explicitly asked.
---

# Verify acceptance

Evidence beats confidence. Assume nothing about the implementation, the existing tests, the new tests, a clean compile or an earlier agent's summary.

**Project conventions.** The project's instruction file (`AGENTS.md` or `CLAUDE.md`) overrides the defaults used here: contracts in `docs/features/`, contract shape in `docs/features/README.md`, run records in `qa-artifacts/validation/`, future work in the project's backlog. Without such a file, use the defaults and say so.

## Steps

1. **Contract:** read `## Acceptance Criteria` in the named contract. No criteria means verification cannot complete; report that instead of inventing them. Report conflicting sources instead of picking one.
2. **Change:** read the diff, changed files, related code, tests, migrations and configuration until you understand what was built.
3. **Checks, once on the final state:** the required commands from the project's instruction file for the touched surface, integration and E2E suites through the project's sanctioned runners only, screenshots for visible scenarios. Record each run (command, revision, result, log path) under the run-record directory, default `qa-artifacts/validation/<date>-<sha>/`. Never claim a command passed that did not run.
4. **Map every criterion** to the cheapest reliable evidence: a focused existing or new test, an integration test, a reproducible run, or static inspection for a simple invariant only. PASS needs evidence that demonstrates the behavior; FAIL means evidence contradicts it; UNVERIFIED means the evidence does not exist. Never promote UNVERIFIED to PASS because the code looks right.
4a. **First-time use criterion:** verify it with a cold walkthrough, never by reading the code. Start a fresh agent with only the URL (or phone number), the user's role and their goal: no repo, contract or project history. It drives the real flow in a browser or on a call and reports every point where it got stuck, guessed or needed knowledge the screen didn't give. Save the report and screenshots in the run record. Any point where it could not continue is FAIL; guesses it recovered from are listed as suggestions.
5. **Negative paths** where they apply: invalid input, forbidden actors, wrong states, dependency failure, repeated execution, parallel requests, data integrity, protected existing behavior. Scale depth to risk; HIGH-risk behavior never passes on visual inspection alone.
6. **Audit the tests:** weak assertions, mocks that bypass the logic, failure paths never executed, tests that would pass with the feature broken. A green weak test is not evidence.
7. **Coverage:** criteria without evidence, behavior outside the contract, unresolved `[NEEDS DECISION]` lines, requirements the implementation quietly changed.

## Write the matrix

Replace the contract's `## Verification` section with one line per criterion, `AC-n | PASS, FAIL or UNVERIFIED | evidence pointer`, pointing at a test file, a validation record or a screenshot folder. No logs, no rounds.

## Report

- Source contract and implementation revision.
- Counts of PASS, FAIL and UNVERIFIED.
- Commands executed with their results.
- Blockers (a failing criterion or a broken project rule) separately from suggestions; suggestions go to the backlog, not to a fix round.
- Verdict, exactly one: **ACCEPTANCE VERIFIED** (every criterion PASS), **NOT READY** (any FAIL), **VERIFICATION INCOMPLETE** (any UNVERIFIED and no FAIL).

If asked to fix: report the failure, make the smallest correction, rerun what it touches, update the matrix and keep the earlier failure visible.

# Agent instructions

Edit only this file; tool-specific files point here. Keep it short: every line loads into every session. A rule that only matters sometimes belongs in `docs/` or a skill.

## Project facts (fill in)

- What this is: `<one sentence>`
- Install / run / test / lint: `<commands>`
- Default branch and release branch: `<names>`
- Never touch without asking: `<systems, folders, data>`
- Backlog: `<where follow-up work is filed>`

## Before asking a question

Read `docs/decisions.md` and `docs/not-doing.md`. If they answer it, follow them and don't ask; if an idea was turned down, don't bring it back. When someone with authority decides something, record it there in their words.

## Which skill when

- Non-trivial behavior change or bug fix → `skills/acceptance-criteria` before building, `skills/verify-acceptance` after.
- Before a production release → `skills/release-check`.
- Closing a piece of work → `skills/promote-durable-knowledge`.

If your tool doesn't load skills by itself, open `skills/<name>/SKILL.md` and follow it.

## Working rules

**Servers and shared systems**
1. Stop a server you started as soon as the work that needed it ends, and say so.
2. Before stopping or restarting anything, check who is using it. Never restart shared services or touch another project's containers; report the problem instead.

**Risky actions**
3. Before a production write, confirm you are on the right system: compare a value from that database with what the live system reports.
4. Archive before deleting: copy the data, confirm the copy, then remove the original.
5. Never print, log or commit secrets or customer data.
6. Production releases, pushes and merges need a person's explicit approval. A passing check is not permission.

**Saying something is done**
7. Before saying "ready to test", go through the real flow in the environment the tester will use. Passing tests don't count as this.
8. Check the real state before saying something is running or finished.
9. Say what failed, what was skipped and what was not checked.
10. Only promise a later check if something will actually trigger it.

**Understanding the request**
11. When a short request could mean two things that cost different work, state your reading in one line before building. When it treats a symptom, name the underlying problem first.
12. When inputs contradict each other, ask once with both readings instead of choosing silently.
13. Make obvious engineering calls and state them in a line. Only ask about real choices.
14. Each question stands alone: what happened, what each option does, your pick.

**Making changes**
15. Make the smallest change that fully solves the task. No unrequested refactors, options or speculative safeguards.
16. Match checks to the change: text or styling gets type checks, focused tests and a look at the screen; data, auth, payments and integrations get integration tests. Run the full suite before merging or when shared code changed.
17. Before adding a test, look for one that already covers it. Merge duplicates.

**Fixing problems**
18. Reproduce a bug before fixing it, and keep the reproduction as a test.
19. The second bug of a kind ends patching: find the shared cause and check the platform's guidance.
20. When a mistake repeats, the fix is a test, hook or script. A written rule alone is the last resort.

**Sessions and delegation**
21. One job per session. When a long session gets an unrelated job, suggest a new one.
22. Brief a delegated agent with the goal, scope, relevant files and what was already ruled out. It writes full output to a file and returns a short report.
23. Send long logs to a file and read back only totals and failures.

## Where lasting facts go

Each fact gets exactly one home:

| Fact | Home |
|---|---|
| Behavior the code already shows | Code and tests |
| Rules for one feature | `docs/features/<feature>.md` |
| Architecture, data model, testing approach | The owning file under `docs/` |
| A choice someone made | `docs/decisions.md` or `docs/not-doing.md` |
| A short rule for many future tasks | This file |
| Future work | The backlog |
| Personal preferences and pointers | Agent memory, if the tool has it |

Don't keep session summaries or handoff logs.

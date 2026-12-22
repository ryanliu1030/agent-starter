---
name: release-check
description: >
  Use before anything goes to production: deploys, promotions, merges or pushes
  to a release branch, go-live. Collects evidence for a short checklist against
  the exact commit. It never grants permission to release.
---

# Release check

1. Read the project's decisions and deployment docs. Name the exact commit and the production target.
2. Work from a clean checkout of that commit. A new commit needs a new check.
3. Record **PASS**, **FAIL** or **N/A** with evidence for every item. N/A needs a reason. Keep secrets and customer data out of the evidence.

| # | Check | Useful evidence |
|---|---|---|
| 1 | The change's acceptance criteria are verified | Verification section of the contract |
| 2 | Required tests and builds pass on this commit | CI run or saved log |
| 3 | No secrets, test keys or data dumps in tracked files | Scan result plus a look at ignored files |
| 4 | Production settings are the production ones | Redacted configuration inspection |
| 5 | Migrations are safe with the old version still running | Migration review, trial run |
| 6 | A backup exists and a restore was tested | Backup date, restore result |
| 7 | Scheduled jobs and retries cannot act twice | Idempotency key, repeated-run result |
| 8 | Errors reach someone who will act | Test alert received, by whom and when |
| 9 | Rollback is written down | Steps, last good version, owner |

4. Report each failure with its consequence and the smallest fix. Never recommend releasing with a failure.
5. If the person who owns the release accepts a gap, record their exact words, the item and an expiry date. Exposed secrets cannot be accepted.
6. Stop and wait for release approval. Your organization's own release process always wins over this list.

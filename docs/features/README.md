# Feature contracts

One file per ticket or feature: `<ticket-or-feature>.md`. Update the existing contract; never start a competing one. Aim for under 150 lines.

```md
# <Feature>

Risk: LOW | MEDIUM | HIGH
Audience: customer | internal

## Intent
Who needs what, and why. Two or three sentences.

## Acceptance Criteria
### AC-1 — <behavior>
GIVEN <state> WHEN <action> THEN <observable result>

## Constraints / Decisions
- Ripple: what else uses this, and whether it changes
- [NEEDS DECISION] <question> · options · recommendation · blocks AC-n

## Implementation Plan
Not yet defined

## Verification
Not yet verified
```

After verification, the last section has one line per criterion:
`AC-1 | PASS | tests/example.test.ts`

# Morning Report

Generated **from `NIGHT-LOG.md`**, not from memory. Concise — the user just woke up.

## Required sections

### Executive Summary
What got accomplished and the final state, in a few lines. Lead with what the user cares about: is it merged and working?

### Implementation
Important changes: files, modules, services, database changes, APIs/integrations, configuration. Point to real paths.

### Research
Findings that actually influenced the implementation. Skip if none.

### Decisions
Each autonomous decision worth knowing about, and why. Pull from the journal's decision table.

### Assumptions
Every inference made in the absence of evidence, and the risk if wrong. This is where the user catches a misread requirement.

### Testing
Only what you actually ran:

```
Unit tests:        PASS
Integration tests: PASS
Type check:        PASS
Lint:              PASS
Build:             PASS
CI:                PASS
```

Not run → say "not run" or "no such command in this project". Never list a check you did not execute. Failures get the real output and what you did about it.

### Pull Requests
Per PR: number/link · what it contains · review status · **merge status**. If merged, say so explicitly with the SHA. If open, say exactly why it is open.

### Remaining Issues
Genuinely incomplete items only. **Do not manufacture follow-up work.** Nothing left → say so.

### Human Decisions Required
Per decision: what must be decided · why it could not be determined autonomously · options · your recommendation.

Nothing needed → write exactly:

> **No human decisions required.**

### Morning Walkthrough
Recommended review order. Typically: merged PR diffs → decisions and assumptions → anything left open → blockers.

## Honesty rules

These override brevity, tidiness, and the desire to look productive.

- Never claim a check passed that you did not run
- Never present partial work as complete
- Never hide a failure, a skipped test, or a workaround
- Never invent follow-up work to look thorough
- If the night went badly, the report says the night went badly and why

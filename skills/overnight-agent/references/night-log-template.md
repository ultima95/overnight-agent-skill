# NIGHT-LOG Template

Copy to `NIGHT-LOG.md` at the start of the session — **outside the repo** (scratch dir or `../<repo>-NIGHT-LOG.md`), or gitignored if it must live inside. Never stage it. Update continuously — after every meaningful step, not at the end.

Purpose: survive context compaction and session death, and be the single source for the morning report. If the session dies at 3am, this file is the only thing the user has.

```markdown
# Night Log — <date> <start time>

## Objective
<the task, in your own words, from the handoff>

## Environment (verified at start)
- Branch: <working branch>  Base: <main/master>  Start SHA: <sha>
- Test:      <exact command>   -> <works / missing>
- Typecheck: <exact command>   -> <works / missing>
- Lint:      <exact command>   -> <works / missing>
- Build:     <exact command>   -> <works / missing>
- gh auth:   <ok / unauthenticated>   CI: <provider / none>

## Current state
<one line, always current: "implementing task 2/4 — adding retry to webhook client">

## Plan
- [ ] 1. <task>
- [ ] 2. <task>
- [ ] 3. <task>

## Progress
### <timestamp> — <task name>
- What: <what changed, which files>
- Result: <outcome>

## Decisions
| # | Decision | Alternatives considered | Why |
|---|----------|------------------------|-----|
| 1 | | | |

## Assumptions
| # | Assumption | Basis | Risk if wrong |
|---|-----------|-------|---------------|
| 1 | | | |

## Research findings
- <source/URL> — <what it established, what it changed in the implementation>

## Validation runs
| Time | Check | Command | Result |
|------|-------|---------|--------|
| | unit tests | | PASS/FAIL |
| | typecheck | | |
| | lint | | |
| | build | | |
| | CI | | |

Paste real output for anything that failed.

## Pull requests
| PR | Title | Self-review | CI | Merge |
|----|-------|-------------|----|-------|
| #  | | done/pending | green/red | MERGED <sha> / open — reason |

## Blockers
| # | Blocker | Scope affected | What I tried | What's needed |
|---|---------|----------------|--------------|---------------|
| 1 | | | | |

## Findings not acted on
<bugs/smells noticed and deliberately left out of scope — for the user, not for you tonight>

## Session end
- Time: <>  Final state: <>
- Report written: <yes/no>
```

## Rules

- Update **as you go**. A journal written at the end is a memory, not a log.
- Record failures, not just successes. A failed approach you abandoned is information.
- Paste real command output for failures. Do not paraphrase a stack trace.
- Every autonomous decision gets a row. That table is what the user reads first.
- If the repo must stay clean, keep the journal outside it and say where in the report.

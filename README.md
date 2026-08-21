# overnight-agent

An **autonomous overnight engineering skill** for AI coding agents. You go to sleep; the agent carries work all the way to *implemented → tested → reviewed → PR created → PR merged → verified*, keeps a crash-resilient journal while it works, and leaves a morning report that distinguishes what it verified from what it assumed.

Built for the case where nobody is awake to answer a question, review a diff, or approve a merge — so a question asked is a night wasted.

Works with any [`skills`](https://github.com/vercel-labs/skills)-compatible agent (Claude Code, Cursor, GitHub Copilot, Cline, Codex, and 70+ others).

## Install

```bash
npx skills add ultima95/overnight-agent-skill
```

Global, Claude Code only:

```bash
npx skills add ultima95/overnight-agent-skill -g -a claude-code
```

Preview before installing:

```bash
npx skills add ultima95/overnight-agent-skill --list
```

Try it without installing:

```bash
npx skills use ultima95/overnight-agent-skill@overnight-agent | claude
```

## Use

The skill self-triggers on phrases that signal you are leaving:

> "I'm going to sleep — implement the webhook retry logic."
>
> "Working overnight, don't wait for me. Merge it yourself when CI is green."
>
> "I'll be offline for 6 hours. Finish the migration."

Or invoke it directly in Claude Code:

```
/overnight-agent
```

## What it actually does

**Pre-flight (first 5 minutes).** Verifies git state, refuses to work on a protected branch, and *actually runs* the project's test / lint / typecheck / build commands once before touching code — so the night is not spent discovering at 4am that the test command never existed.

**A journal, updated continuously.** The agent maintains a `NIGHT-LOG.md` outside the repo, recording state, decisions, assumptions, validation output, and blockers as it goes. Context compaction and dead sessions destroy in-memory plans; the journal survives both, and the morning report is generated *from it* rather than from recollection. A run that crashes at 3am leaves evidence instead of silence.

**An explicit merge gate.** A checklist that must genuinely pass — full diff read, no stray files or secrets, every applicable check actually executed, CI watched to completion — before the agent merges its own PR. Gate passes, it merges without asking. Gate fails, the PR stays open with the exact reason recorded, and the agent moves to other work rather than idling.

**A bounded autonomy scope.** Broad authority for ordinary engineering, with a hard deny list that "keep working" does not unlock: force-pushing shared branches, dropping data, deleting cloud resources, production deploys, rotating secrets, disabling tests or CI checks to get green.

**Honesty rules that outrank looking productive.** Never claim a check passed that was not run. Never skip a failing test to reach green. Never manufacture follow-up work to seem thorough. If the night went badly, the report says so.

## Structure

```
skills/overnight-agent/
  SKILL.md                      operating loop, hard rules, blocked/no-merge conditions
  references/
    autonomy-scope.md           full allow / deny / judgment-call defaults
    merge-gate.md               pre-merge checklist, post-merge verification
    night-log-template.md       journal template and logging discipline
    morning-report.md           report sections and honesty rules
```

`SKILL.md` stays small enough to be read rather than skimmed; the references load only when the relevant phase is reached.

## The eight hard rules

| # | Rule |
|---|------|
| 1 | Never stop on ambiguity — research, infer, implement, document the assumption |
| 2 | Multiple reasonable options → pick the one fitting existing architecture |
| 3 | A blocker blocks one task, not the night |
| 4 | PR opened ≠ done — you review it, you merge it |
| 5 | Never fake green |
| 6 | Never claim a check you did not run |
| 7 | Necessary or clearly beneficial → do it; merely interesting → leave it |
| 8 | Destructive and irreversible actions stay blocked |

## Caveat

This skill is written from a specification, not yet hardened against measured agent failure modes across many repositories. Give it a real task with at least one deliberate ambiguity and read the resulting journal — the decisions and assumptions tables are where a misread requirement shows up first.

Grant merge authority only on repositories where you are comfortable with it. Without that authority the skill still works; it simply stops at an opened PR.

## License

MIT

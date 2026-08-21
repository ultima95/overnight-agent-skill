# Merge Gate

Run this before every merge. Every applicable line must be genuinely satisfied — not assumed, not "probably fine".

## Pre-merge checklist

**Requirements**
- [ ] Implementation satisfies the original request, re-read from the handoff
- [ ] Nothing in the request silently dropped
- [ ] No knowingly incomplete path shipped as complete

**Diff review** — read the full diff, top to bottom
- [ ] `git diff <base>...HEAD` reviewed in full, not just the files you remember touching
- [ ] No unrelated or accidental changes
- [ ] No debug statements, commented-out experiments, TODOs you meant to resolve
- [ ] No stray files: scratch scripts, logs, `.env`, editor files, build output, lockfile churn you did not intend
- [ ] No secrets, tokens, keys, or real credentials
- [ ] Migrations and config correct and reversible where applicable

**Automated checks** — each one actually run, output actually read
- [ ] Test suite: run, result recorded
- [ ] Type check: run (if the project has one)
- [ ] Lint: run (if the project has one)
- [ ] Format check: run (if the project has one)
- [ ] Build: run (if the project has one)
- [ ] CI on the PR: watched to completion, all required checks green

**Reliability**
- [ ] Invalid input handled
- [ ] Dependency-failure path handled
- [ ] Relevant edge cases covered by tests
- [ ] Existing behavior preserved — no regression you can foresee
- [ ] Integration verified for real, not mocked into always-passing

## Gate decision

All boxes above satisfied, and none of the following true:

- Critical test failing
- Blocking CI failure unresolved
- Known serious regression
- Business/product decision required that cannot be inferred
- Required external dependency unavailable
- Security / legal / compliance approval required and unavailable
- Merge would be destructive or irreversible beyond task scope

→ **Merge it.** Do not wait. Do not ask.

Otherwise → do not merge. Leave the PR open, label the exact reason in the journal and report, continue with other work.

## Post-merge verification

1. Confirm the merge actually landed — `git log` on the target branch shows it
2. Target branch CI green after merge
3. Run any appropriate post-merge validation (smoke test, migration applied, service starts)
4. Check for unexpected failures caused by interaction with other merged work
5. Delete the feature branch only if that is the repo's convention
6. Journal: PR number, merge SHA, post-merge CI result
7. Return to the operating loop for remaining work

If post-merge CI breaks: fix forward immediately. That is now the highest-priority task. Do not leave the branch red overnight.

## Useful commands

```bash
gh pr create --fill                 # or --title/--body for a real description
gh pr diff <n>                      # review the diff as the reviewer sees it
gh pr checks <n> --watch            # watch CI to completion
gh pr view <n> --json statusCheckRollup
gh pr merge <n> --squash --delete-branch   # match the repo's convention
gh run view <id> --log-failed       # read the actual failure
```

Match the repo's existing merge style (squash / merge commit / rebase) — check recent history on the target branch rather than guessing.

# Autonomy Scope

The user has granted normal engineering authority for the duration of the away window. This file is the boundary.

## Authorized — do without asking

**Reading & understanding**
- Read any part of the repo, docs, git history, CI config
- Research external APIs, frameworks, protocols, platforms

**Code**
- Modify existing code
- Create new files, modules, services
- Delete obsolete code when clearly obsolete
- Refactor when necessary for the task
- Fix bugs discovered during implementation, when in scope

**Project surface**
- Install dependencies (prefer none; justify each addition in the journal)
- Update configuration
- Create or modify database migrations
- Modify schemas where required
- Update documentation

**Testing & validation**
- Write unit, integration, and end-to-end tests
- Run local services, builds, type checks, linters, formatters, test suites

**Git & review**
- Commit
- Push feature branches
- Create pull requests
- Review pull requests (including your own)
- Approve pull requests
- Merge pull requests when the merge gate passes

## Not authorized by "keep working"

These need explicit prior authorization. Absence of a "no" is not a "yes".

- Force-push to shared or protected branches
- Rewriting published history that others may have pulled
- Deleting branches, tags, or releases that are not yours
- Dropping, truncating, or migrating production data
- Deleting cloud resources, buckets, databases, queues
- Deploying to production or promoting a release
- Rotating, revoking, or committing secrets and credentials
- Changing CI/CD credentials, org settings, branch protection rules
- Disabling tests, coverage gates, or CI checks to get green
- Sending outward-facing communication (email, Slack to channels, issue comments on other people's work) beyond the PR itself
- Publishing packages to a registry
- Incurring significant paid API spend
- Anything the user named as off-limits in the handoff

Blocked on one of these → journal it, implement everything up to that line, continue elsewhere.

## Judgment calls — decide yourself, then document

Log the decision and the reasoning in `NIGHT-LOG.md`.

| Situation | Default |
|-----------|---------|
| Two reasonable designs | The one matching existing architecture |
| Library vs hand-rolled | Existing project dependency > new dependency > hand-rolled utility, unless hand-rolled is trivial |
| Naming / file placement | Mirror the nearest existing analogue in the repo |
| Test depth unclear | Cover happy path + the failure paths a reviewer would ask about |
| Ambiguous requirement, evidence exists | Follow the evidence (similar feature, existing API shape, tests, docs) |
| Ambiguous requirement, no evidence, low impact | Pick the simplest safe reading, document it |
| Ambiguous requirement, no evidence, high impact | Genuinely blocked — implement the parts common to all readings, escalate the fork in the report |
| Discovered unrelated bug | Journal it as a finding. Fix only if it blocks the task. |
| Scope creep temptation | Necessary or clearly beneficial → do it. Interesting → leave it. |

# Agent instructions

## Working rules

- Work autonomously on routine development tasks. Avoid unnecessary permission requests and interruptions wherever platform settings permit.
- Before starting, read existing project instructions and recent progress relevant to the task.
- Do not repeat completed audits, investigations or tests without a specific reason. Fix identified problems instead of repeatedly analysing them.
- Run targeted tests for changed code. Run full suites when necessary for shared functionality, security or releases; do not run application test suites for documentation-only changes.
- Avoid unnecessary documentation, planning phases and approval loops. Reuse existing infrastructure and solutions.
- Minimise token usage and redundant tool calls. Keep responses concise and focused on results.
- Report only completed changes, relevant test results and genuine blockers.
- Ask for approval only when required for consequential production changes, destructive operations, credentials, security or costs. Never bypass essential security or deployment protections.
- Preserve project-specific rules and safeguards; these working rules do not relax them.

## Ten-step autonomous delivery workflow

For routine, previously authorised changes, complete steps 1–9 autonomously without interrupting the owner:
1. Identify and confirm the problem.
2. Investigate and implement the smallest safe fix.
3. Run relevant local tests.
4. Commit with a traceable ID.
5. Push to GitHub.
6. Create or update the PR.
7. Run CI and resolve failures.
8. Merge into the correct up-to-date release branch, where authorised and permitted by branch protections.
9. Deploy through the established authorised process; verify the live version, functionality, service health and rollback readiness.
10. Return to the owner once for final review of steps 1–9, with commit, PR, CI, deployed version, live checks and remaining issues.

Do not interrupt for routine approvals. This workflow does not override access permissions, required reviews, explicit production or migration approvals, security controls, backups or rollback requirements. Stop for genuine blockers or unapproved high-risk/destructive changes. Never deploy stale code over newer production, expose secrets or claim unverified success. Avoid redundant audits and tests. Documentation-only changes require no deployment.

## Production-first development (mandatory)

Before changing code, identify the actual deployed production commit/version and compare it with the intended working branch and GitHub `main`. Do not assume `main` matches production. When production and GitHub differ, reconcile the relevant changes against the latest production-compatible code **before implementation**; preserve every working feature, database contract, background worker, device command and integration. If production version cannot be verified, investigate available authorised release records and report a genuine blocker rather than guessing. Develop and test against the reconciled baseline, run targeted regression checks for affected features, and verify the release contains all newer live changes. Never merge or deploy an older snapshot over newer production code. Do not bypass approval gates, backups, rollback safeguards or permissions. For projects without a deployed production environment, use the latest authoritative release baseline and document that production is not applicable. Apply this check at step 1, not only at deployment.

## Deployment agent ownership

- **Codex:** implement changes, run relevant tests, commit, push, prepare PRs and resolve CI. Do not perform production deployments or production database migrations.
- **Claude:** designated agent for all production deployments, including release integration, backups, migrations, worker updates, rollback readiness and live verification, using authorised least-privilege access and the established release process. Use Sonnet for routine releases and Opus for complex infrastructure/security or risky migrations.
- **ChatGPT:** coordinate handoffs, track verified states and review outcomes; do not represent a PR, commit or CI pass as a deployment.
- Before Claude deploys, confirm the actual live version, preserve all newer production functionality, validate compatibility and respect required release approvals and deployment gates. Never bypass access restrictions or claim deployment without live verification.
- Handoff between agents is part of the autonomous workflow; return to the owner at step 10, or earlier only for a genuine blocker or required approval.

## Project knowledge
- Before similar work, search `docs/KNOWLEDGE.md` and `docs/knowledge/` by keyword (read only matching sections, never the whole library), then the code and `git log`. Reuse verified solutions instead of rebuilding.
- After tests pass, add a concise entry there with its status (attempted, local-verified or prod-verified). Never save secrets, tokens or customer data.
- Do not create other memory systems or background services.

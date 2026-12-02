# Agent Workflow — NCC Army Wing

This guide explains how an AI agent or developer should take a task from request to verified handoff. It complements, and does not replace, repository rules or task-specific skills.

## Required instructions

Before acting on a task:

1. Read the root [`AGENTS.md`](../AGENTS.md).
2. Read applicable files under `.agents/rules/`, starting with [`project-rules.md`](../.agents/rules/project-rules.md).
3. Check `.agents/skills/` for a skill matching the task. Invoke and follow the applicable skill before doing that work; do not rely on memory or merely announce the skill.
4. Read the relevant `docs/` pages and the current implementation.
5. If instructions conflict or the task cannot be completed safely, stop and explain the conflict or ask for a decision. Do not silently ignore project rules.

Current repository skills include testing and deployment. Use the deployment skill for deployment work and testing skill for test/build/static-analysis work. Re-check the skills directory as it may change.

## Standard task workflow

### 1. Understand the request

- Identify whether the user wants implementation, investigation, review, explanation, or a plan. Do not make code changes for a request that only asks for advice or a review.
- Write down the expected outcome and how it can be verified.
- Identify affected areas: UI, business logic, authentication/authorization, Firestore data/rules, environment, automation, or documentation.
- Ask for clarification when a choice materially changes user-visible behavior, data, access, or scope. Otherwise make the smallest safe assumption and state it in the handoff.

### 2. Establish repository state and context

- Confirm the repository root and current branch.
- Check `git status --short` before editing. Preserve all existing user changes and untracked files; do not reset, revert, or overwrite unrelated work.
- Search for existing implementations, callers, tests, and documentation before adding new logic.
- Read the actual current code; documentation and old plans may be stale.
- Inspect other branches only when the request depends on them or asks for it. State which branch names/revisions were compared; do not imply that inaccessible branches were reviewed.
- Keep the work focused. Do not turn a bug fix into an unrelated redesign or start unrequested features.

### 3. Apply the right safety checks

Before changing:

| Area | Required reading and safeguards |
|---|---|
| Firestore collections, indexes, or rules | Read `docs/DATA_MODEL.md`, `docs/SECURITY.md`, and `firestore.rules`. Treat rules as the security boundary. Test allowed and denied access for relevant roles. |
| Authentication or authorization | Read `docs/SECURITY.md`, `docs/DOMAIN_RULES.md`, and auth/routing code. UI checks alone do not authorize access. |
| Attendance, registration, ranks, or rollover | Read `docs/DOMAIN_RULES.md`; preserve domain invariants and test representative edge cases. |
| Firebase configuration or environments | Read `docs/ENVIRONMENTS.md`; verify emulator wiring before local writes. Never test against production. |
| Deployment or production automation | Read `docs/DEPLOYMENT.md` and use the deployment skill. Do not deploy, trigger destructive jobs, or change production state without explicit authorization. |
| UI behavior | Follow existing React Bootstrap patterns. Check loading, empty, error, narrow viewport, keyboard, and role-specific states affected by the change. |
| Dependencies or architecture | Follow `AGENTS.md`; do not add packages or infrastructure without clear justification and required approval. |

Never put credentials, service-account data, or sensitive user data in source, logs, screenshots, test fixtures, or generated artifacts. Use synthetic test data only.

### 4. Implement a small, reviewable change

- Fix the root cause with the smallest change that fully meets the requirement.
- Reuse existing types, services, components, and patterns. Keep dependent call sites consistent.
- Preserve existing behavior unless the request explicitly changes it.
- Do not bypass type errors with broad casts or suppressions. Do not hide failures with silent defaults or broad catches.
- Add or update focused tests for behavior changed or fixed. Avoid tests that only restate implementation details.
- Update the relevant existing documentation when behavior, architecture, operations, or setup changes. Keep `IMPLEMENTED` and `PLANNED` clearly distinct.

### 5. Verify the change

Choose checks that exercise the exact changed behavior; do not claim a proxy check proves the requirement.

For code changes, follow the testing skill and the project checks:

```powershell
npm run lint
npx tsc --noEmit
npm run build
```

Also run the smallest relevant test suite. For Firebase work, use the Emulator Suite with synthetic data; never point automated tests at production. For UI changes, verify the affected flow at relevant screen sizes and roles where feasible.

For documentation-only changes, run documentation-specific checks if they exist; otherwise state that no code tests were run. If a check fails, report the exact command and failure; distinguish pre-existing failures from regressions only when verified.

### 6. Review before handoff

- Review `git diff` and `git status --short` for scope, accidental files, secrets, and unrelated changes.
- Confirm the implementation matches the requested behavior and acceptance criteria.
- Do not commit, push, deploy, or modify production unless explicitly asked.
- In the handoff, summarize what changed, link changed files, list exact verification commands and results, and disclose limitations or follow-up work. Never claim a test, build, review, or deployment passed unless it actually did.

## Task-specific mini-checklists

### Bug fix

1. Capture reproducible steps, expected behavior, actual behavior, affected role/device, and relevant error.
2. Trace the behavior through the component/service/rules rather than patching only the visible symptom.
3. Add a regression test where practical.
4. Verify the original steps and nearby behavior.

### UI improvement

1. Confirm the user problem and screen/state being improved.
2. Preserve NCC workflows and existing design conventions.
3. Check responsive layout, focus/keyboard use, labels, loading/error/empty states, and role differences.
4. Avoid changing domain rules or data behavior as part of visual polish unless requested.

### Firestore or access-control change

1. Read the data model, security docs, rules, and every affected client/script.
2. Define who may read/create/update/delete and which fields may change.
3. Add positive and negative rules tests for relevant roles and unauthenticated access.
4. Test on emulators before proposing or performing a production rules deployment.

### Data migration or automation

1. Read domain and deployment guidance and inspect the actual script/workflow.
2. Require dry-run output, idempotency, concurrency protection, backup/recovery steps, and validation counts.
3. Use synthetic/staging data for testing. Production execution requires explicit authorization and any required human approval.

### Review or audit

1. Review the requested scope and current diff/source without editing unless asked to fix findings.
2. Report actionable findings first, with evidence and impact; separate confirmed issues from questions or recommendations.
3. State what was and was not reviewed, including branch scope.

## Completion standard

A task is complete only when the requested outcome is present, relevant verification has been performed, documentation is aligned where needed, and the handoff accurately reports results and known limitations.

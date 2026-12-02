# NCC App — Production Operations and Maintenance Plan

**Status:** Proposed operating plan
**Assessment date:** 2026-12-02
**Scope:** Existing React/TypeScript/Vite application, Firebase services, and GitHub Actions automation.

This plan consolidates and revises the maintenance-mode, Ops Toolkit, and Developer Control Center proposals against the repository. It favors reliable, security-enforced operations over adding a large dashboard before the underlying controls are safe.

## 1. Executive assessment

The proposals identify real operational needs, especially maintenance communication, least-privilege technical access, safe automation, and better recovery practices. They are **not safe to implement as written**. Several designs rely on frontend checks or Firestore writes that the current rules would not securely constrain.

### Repository baseline checked

The available branches and their checked-out revisions were:

| Branch | Revision | Relevant state |
|---|---|---|
| `main` | `74ef77d` | Current production-oriented baseline |
| `local-changes` | `87a784e` | Current work branch; auth/profile-loading, route, report, and script changes |
| `ui-mockup` | `11c1065` | Adds Playwright/emulator-related work and testing documentation |

Across these branches, no maintenance control, `settings/system` schema, `isDeveloper` capability, Ops Toolkit, `analytics_daily`, or `error_logs` implementation was found. `main` and `local-changes` have no relevant Ops-control implementation. `ui-mockup` adds browser tests and emulator connection code, but it is a separate branch and has not been incorporated into the current branch.

The current app already has:

- Firebase Auth, Firestore, Hosting, and Analytics initialization in `src/shared/config/firebase.ts`.
- Role-based route UX in `src/components/common/ProtectedRoute.tsx` and Firestore authorization in `firestore.rules`.
- Admin settings, including a GitHub PAT form, in `src/pages/dashboard/settings/AdminSettings.tsx`.
- Browser-side GitHub workflow dispatch using that PAT in `src/shared/utils/githubActions.ts`.
- GitHub Actions automation and Admin SDK scripts for cleanup, verification sync, and year rollover.
- CI for lint, type-check, and build in `.github/workflows/ci.yml`; no production deployment workflow is defined there.
- Rollover dry-run/snapshot mechanisms, but no documented recurring Firestore backup-and-restore drill.

The `ui-mockup` branch includes Playwright tests and emulator wiring. Its Firebase flag is named `VITE_USE_FIREBASE_EMULATOR`, while the existing environment docs describe `VITE_USE_EMULATORS`; this needs to be reconciled before relying on it. Its test/CI work should be reviewed and integrated through a normal PR, not assumed to be active on the current branch.

### Critical issues in the proposals

1. **A client-side maintenance overlay is not a security or write lock.** Existing clients can continue using Firestore directly, stale tabs can remain open, and in-flight writes can complete. The overlay is useful for user communication and navigation only. Risky writes need enforcement at the relevant service/rules or trusted server boundary.
2. **Do not add `isDeveloper` to `users/{uid}` with the current rules.** The current owner update rule permits owners to update their own user document. The Ops spec itself leaves field-level enforcement to the UI, which is not an authorization boundary; a user could grant themselves the capability.
3. **Do not keep a GitHub PAT in Firestore or send it from the browser.** `AdminSettings` reads and writes `settings/github`, and `githubActions.ts` uses the token in browser requests. Password-masking a form does not protect a token from authenticated readers, browser tooling, or the client bundle/runtime.
4. **A separate Hosting site is not a separate trust boundary.** It can separate UX and deployment, but it shares Firebase Auth, Firestore rules, and project-level risk. Authorization must be enforced server-side.
5. **The proposed telemetry collections are unsafe as specified.** Authenticated clients could forge or inflate counters; a per-session increment is not a unique-user count; unrestricted log creation can create abuse/cost exposure; stacks, URLs, user agents, names, and role/year breakdowns can expose personal data.
6. **A Firestore version string is not a reliable deployment control.** It can be out of sync with Hosting and can create reload loops. It cannot force offline or malicious clients to update; server-side rules remain authoritative.
7. **Current environment/test documentation is behind the `ui-mockup` branch.** Emulator isolation and tests must be made consistent and merged before being treated as safeguards. Do not run local development against production data.

## 2. Operating principles

- **Protect people and records first.** Cadet records and attendance are operational data; do not use production data for tests or demos.
- **Treat Firebase Rules as the authorization boundary.** Frontend routes, hidden controls, and an unlisted URL are not security controls.
- **Separate unit authority from technical authority.** NCC roles (`member`, `admin`, `superadmin`, `alumni`) describe unit responsibilities, not developer privileges.
- **Never place a durable secret in a browser-readable store.** Use GitHub Secrets/Environments or a trusted server-side service.
- **Prefer reversible, observable changes.** Preview, dry-run, back up, validate, and document a rollback before high-impact work.
- **Fail safely and visibly.** A control-plane/network failure must not silently look like an authoritative “maintenance off” state. Keep public app availability understandable, and enforce write pauses where they matter.
- **Use the smallest control surface that works.** An Ops portal is optional; secure workflows and reliable runbooks are higher priority.
- **Make ownership explicit.** Keep at least two named maintainers with MFA, documented handover, and an emergency contact path. Do not make a single student account the only recovery mechanism.

## 3. Target architecture

### 3.1 Environments

1. **Local:** Auth and Firestore emulators, deterministic synthetic seed data, and no production credentials.
2. **Staging:** A separate Firebase project with synthetic data and separate secrets. Use it for rules, migrations, auth flows, and deployment rehearsals.
3. **Production:** `ncc-app-200cdt`, with least-privilege access and approved releases.

The current docs describe staging as unnecessary and emulator integration as planned. Revisit that decision: a small staging project is warranted before changing security rules, access-control flows, maintenance behavior, or rollover logic. Never copy production PII into it.

### 3.2 Operator identity and authorization

- Keep NCC roles and technical operator access independent.
- Prefer a dedicated Firebase Auth custom claim such as `opsOperator`, set only by a restricted Admin SDK process. The claim must not be writable through the user profile UI or Firestore user-document updates.
- Bootstrap/revoke operators through a reviewed, auditable procedure. Require MFA on operator accounts; keep two independent break-glass owners. Superadmin status should not silently grant technical access unless that is an explicit governance decision.
- If an Ops UI is built, protect both its routes and every Firestore/server operation. The UI is not the enforcement layer.
- Do not allow ordinary operators to grant their own privileges. For privilege changes and destructive operations, require a second-person review or protected GitHub Environment approval.

### 3.3 System state and maintenance

Use a narrowly defined, versioned, client-safe system-state document, for example `settings/system`. It may contain only fields that are safe for public clients to read:

- Maintenance enabled/disabled, user-facing message, and optional ETA.
- Optional broadcast banner and expiry.
- Optional non-sensitive feature availability state.
- Schema version and server timestamp.

Do **not** put PATs, secrets, operator email/name, private incident notes, access lists, or sensitive analytics in this public state. Keep operator audit events in a separate immutable log.

The app may subscribe with `onSnapshot` and show a full-screen maintenance/status screen. On startup, show a clear loading/status state. If the listener fails, report that the state is stale and offer retry; do not claim the system is definitely open or definitely under maintenance. Keep the public site usable where safe, but make write-critical operations fail safely when their server/rules check cannot establish that writes are allowed.

Maintenance mode is a **coordination and UX control**, not a universal lock. For a migration or data-risk incident, also pause relevant writes using a tested server-enforced mechanism. Do not assume one overlay stops writes from old clients.

### 3.4 GitHub Actions and secrets

- Revoke/rotate the PAT currently stored in `settings/github`; remove the browser form and direct GitHub API calls after a replacement is ready.
- Preferred immediate workflow: maintainers trigger the existing GitHub Actions workflows in GitHub, with protected environments for destructive jobs. This avoids shipping a replacement secret-bearing browser flow.
- If in-app triggers are required, add a small trusted server-side endpoint (for example, a Firebase callable function) that authenticates the operator claim, validates an allowlisted workflow and inputs, applies rate limits, records the actor, and keeps GitHub credentials server-side. Do not proxy arbitrary repository/ref/workflow values.
- Use narrowly scoped GitHub credentials, restrict workflow permissions, pin third-party Actions to reviewed immutable revisions where practical, and protect the production environment with approval for rollover/destructive actions.
- Store Firebase Admin credentials only in GitHub Secrets/Environments (or migrate to workload identity federation if feasible). Never expose service-account JSON to Vite/client code.

### 3.5 Feature controls, versioning, and observability

- Feature toggles may disable UI flows, but they do not replace rule checks. Define and test exactly which reads/writes each flag controls before adding a toggle.
- Keep deployment identity in build metadata (commit/build ID) and release records. Use Firebase Hosting’s immutable assets and release history. If a stale-client prompt is later added, it should compare a compatible build identifier/minimum supported build, provide a reload action, prevent loops, and never replace server-side authorization.
- Use Firebase Analytics only for explicitly approved, aggregate product metrics. Do not build user profiling from per-session Firestore writes.
- For client errors, evaluate an established error-monitoring provider or Firebase-supported observability with privacy review, redaction, retention, access control, and sampling. Do not stream arbitrary stacks and user identifiers into an open Firestore collection by default.
- Maintain an operator audit trail for control changes and destructive automation. Logs should be append-only, actor-attributed, timestamped by the trusted server, and free of tokens and unnecessary personal data.

## 4. Prioritized implementation roadmap

### Phase 0 — Contain current credential risk

**Priority: immediate**

- Inventory and revoke/rotate the GitHub PAT in `settings/github`; review its scope and GitHub audit activity.
- Temporarily use GitHub’s Actions UI for manual workflow dispatches; do not create another client-side PAT workaround.
- Restrict access to `settings/github` while migration is underway, then remove the token document and code path.
- Confirm production Firebase, GitHub, Cloudinary, and EmailJS secrets are not present in the repository or client build. Rotate any confirmed exposure.
- Record two maintainers, account recovery steps, and the authorized production operators.

**Exit criteria:** No browser-delivered GitHub credential; manual automation still works; operator ownership and recovery are documented.

### Phase 1 — Make development and testing safe

**Priority: before new controls or production rule changes**

- Reconcile the emulator implementation from `ui-mockup` with current `local-changes`; standardize the emulator environment variable and fail fast if a test/dev run would connect to the production project.
- Seed only synthetic users/data in the emulators. Ensure browser tests and CI use emulator endpoints and fake credentials only.
- Bring suitable Playwright smoke tests into the maintained branch after review. Keep CI artifacts free of real personal data.
- Add Firestore rules tests for the existing role matrix, immutable collections, and owner updates. Specifically test that a user cannot change role, status, or any future operator capability on their own document.
- Add focused tests for high-risk utilities and authentication/route loading behavior.
- Make lint, type-check, build, and the selected safe automated tests required PR checks. Resolve known failures rather than documenting them as acceptable.

**Exit criteria:** Local and CI tests cannot touch production; rules tests demonstrate denied and allowed cases; required checks run on PRs to `main`.

### Phase 2 — Secure operator access and automation

**Priority: before an Ops UI**

- Decide and document the operator authorization mechanism; implement operator claims through Admin SDK, not a mutable Firestore profile field.
- Tighten `users/{uid}` update rules using explicit affected-field allowlists. Preserve required profile behavior while explicitly forbidding self-service role/status/operator changes.
- Restrict `settings/github` reads/writes, migrate to server-side GitHub credentials or GitHub UI dispatch, then remove token storage and browser fetch code.
- Protect destructive GitHub workflows with production Environment approvals, minimal workflow permissions, validated inputs, concurrency protection, and clear run summaries.
- Add rules tests and an access-control review before deploying these changes.

**Exit criteria:** No self-escalation path; only approved operators can invoke technical operations; secret material is never returned to a browser.

### Phase 3 — Reliable deployment and recovery

- Require pull requests, code-owner/reviewer approval for rules, auth, rollover, and automation changes, and green CI before merging.
- Add a staging Firebase project with synthetic data. Deploy and verify there before production for schema/rules changes and risky releases.
- Establish a deployment checklist: linked change, backup/migration plan, staging result, approval, production verification, and rollback owner.
- Separate Hosting rollback from rules/data recovery: reverting a Hosting release does not revert Firestore rules or data.
- Configure scheduled Firestore exports to a restricted backup destination with retention and access controls. Document restore steps and perform restore drills into staging.
- Keep data changes backward-compatible where possible: expand schema/rules, migrate, validate, then remove old behavior in a later release.

**Exit criteria:** A maintainer can recover the app build and restore a verified backup without relying on one person or untested manual knowledge.

### Phase 4 — Maintenance and incident controls

- Define the public system-state schema and security rules; only the approved operator identity can change it.
- Build the app maintenance screen and optional public banner. Keep it independent of the dashboard so it can render before login.
- Test no document, malformed document, listener outage, offline state, reconnect, active session, and in-flight write cases.
- For changes requiring writes to stop, implement and test the relevant server-enforced write pause. Identify collections and operations explicitly; do not claim global lockout if any write path remains open.
- Write an incident runbook: declare incident, assign incident lead, communicate status, preserve evidence, disable only affected writes/features, verify recovery, and publish follow-up actions.
- Document break-glass access through Firebase Console/GitHub, with MFA and two-person access review.

**Exit criteria:** Operators can communicate maintenance, know what is and is not blocked, recover from control-plane failure, and verify state before reopening writes.

### Phase 5 — Observability and operational dashboard

- Start with Firebase/GitHub provider consoles and a small set of reviewed alerts for auth, Firestore, Hosting, workflow failures, and quotas.
- Set initial service-level objectives only after observing normal operation; do not invent availability or latency promises unsupported by current measurements.
- If a portal is justified, begin read-only: current deployment/build, workflow status, maintenance state, backup status, and links to provider consoles.
- Add control actions one at a time, with server-side authorization, confirmation, validation, audit, and rollback.
- Add only privacy-reviewed aggregate metrics and error reporting. Define retention and access before collecting data.

**Exit criteria:** An on-call maintainer can identify the current release, key service health, failed workflows, and active incidents without exposing credentials or unnecessary user data.

### Phase 6 — Optional Ops Toolkit

Build a separate Hosting site only if the team has a demonstrated need. It may share code/types with the app, but sharing the Firebase project does not provide isolation.

Recommended order:

1. Operator sign-in and authorization, with no privileged action.
2. Read-only release/workflow/maintenance status.
3. Maintenance and banner controls using the secure write path.
4. Allowlisted automation triggers with approvals and run-result links.
5. Feature controls after each flag has an explicit, tested effect.
6. Analytics/error views only after privacy, abuse, retention, and cost review.

Do not build a credentials vault, arbitrary GitHub workflow runner, client-written analytics counter, or unrestricted error-log feed.

**Exit criteria:** Each portal action has server-enforced authorization, input validation, audit evidence, tests, and an operational rollback.

## 5. Production procedures

### Routine release

1. Open a PR with scope, risk, test evidence, and data/rules impact.
2. Review and pass required CI; run relevant emulator/rules tests.
3. Deploy to staging and verify key public/authenticated flows with synthetic accounts.
4. For risky changes, confirm backup freshness, rollback owner, and maintenance/write-pause plan.
5. Approve and deploy production through a restricted workflow.
6. Verify Hosting release, auth, public pages, member/admin flows, and affected data operation.
7. Monitor errors/workflows and record the release/build ID.
8. If unhealthy, roll back Hosting where appropriate and separately restore prior rules/data as needed.

### Year rollover or destructive data automation

1. Confirm the target year/date and authorized approvers.
2. Confirm a recent backup and restore readiness; preserve existing immutable rollback snapshots.
3. Run dry-run and review expected counts (promotions, graduations, auth deletions, skipped records).
4. Obtain second-person approval for production execution.
5. Use concurrency protection so two runs cannot overlap; require idempotency and checkpointed progress.
6. Execute and retain a redacted run summary; verify user/alumni totals and representative records.
7. Run queued cleanup as a separate approved step; do not delete accounts before record validation.
8. If counts or invariants fail, stop follow-on jobs and restore/reconcile using the tested procedure.

### Incident severity and communication

- **SEV-1:** Unauthorized access, suspected credential compromise, broad data loss/corruption, or app unavailable for most users. Contain access/secrets first, preserve evidence, notify accountable maintainers/unit owners, and communicate a user-facing status.
- **SEV-2:** Major feature or workflow unavailable, data integrity risk contained to a subset, or a time-sensitive automation failure. Disable affected writes/feature, assign an owner, and provide an ETA only when supportable.
- **SEV-3:** Limited defect with a safe workaround. Track, prioritize, and include in a normal release.

Every incident should record timeline, impact, cause, remediation, and follow-up work. Blameless review is for learning; it does not replace access or change accountability.

## 6. Decisions to make before implementation

1. Who is the accountable production owner, and who are the two break-glass maintainers?
2. Which unit officials approve technical operators and production data operations?
3. Is a separate staging Firebase project acceptable, and who pays/owns it?
4. Should an in-app workflow trigger be built, or is GitHub Actions UI sufficient initially?
5. What user data may be collected for product analytics/error monitoring, for what purpose, and for how long?
6. Which exact Firestore writes must stop during each class of maintenance or migration?

## 7. Source documents and repository references

The three supplied proposals were reviewed as source material, not accepted as authoritative implementation truth:

- `maintenance-mode-plan.md` — maintenance page/provider proposal.
- `ops-toolkit-specification.md` — dual portal, telemetry, controls, and automation proposal.
- `developer-control-center-plan.md` — operator-capability and control-center proposal.

Repository documentation to keep aligned with approved decisions:

- [Security model](./SECURITY.md)
- [Data model](./DATA_MODEL.md)
- [Environment strategy](./ENVIRONMENTS.md)
- [Testing strategy](./TESTING.md)
- [Deployment procedure](./DEPLOYMENT.md)
- [Architecture decisions](./DECISIONS.md)

Relevant implementation surfaces:

- [Application composition](../src/app/App.tsx)
- [Firestore rules](../firestore.rules)
- [Admin settings](../src/pages/dashboard/settings/AdminSettings.tsx)
- [GitHub workflow helper](../src/shared/utils/githubActions.ts)
- [Firebase initialization](../src/shared/config/firebase.ts)
- [CI workflow](../.github/workflows/ci.yml)

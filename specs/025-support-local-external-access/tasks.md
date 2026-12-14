# Tasks: Support Local and External Zunera Access

**Input**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [access contract](contracts/access-origin-contract.md), and [quickstart.md](quickstart.md)\
**Branch**: `025-support-local-external-access` in specs, backend, and frontend\
**Tests**: Required by SQR-003 and the constitution. Write focused tests before behavior where practical; prove CSRF and cookies over live HTTP because Laravel unit requests alone cannot establish those properties.\
**Delivery gate**: Complete all Phase 2 backend contract, validation, security, auth-mail, gateway, and test tasks before any frontend task in Phases 3–5. No new package, public API endpoint, database migration, or production deployment.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm coordinated branches and a clean baseline before security changes.

- [X] T001 Verify `025-support-local-external-access` in `./.git/HEAD`, `../zunera-backend/.git/HEAD`, and `../zunera-frontend/.git/HEAD`; leave the frontend's pre-existing untracked `../zunera-frontend/Jenkinsfile` untouched.
- [X] T002 Run baseline backend auth tests in `../zunera-backend/tests/Feature/Auth/` and record current latency fixture from `../zunera-backend/tests/Performance/AuthenticationLatencyTest.php` for the 10% p95 regression check.

---

## Phase 2: Foundational (Feature-wide Backend Gate)

**Purpose**: Complete the shared backend contract for local access, external access, and hostile requests before frontend work. Origin validation, cookie scope, and mail links cross all three stories, so these backend tasks form one blocking gate.

**Gate**: Run T023 successfully before starting T024 or any other frontend edit.

### Tests first

- [X] T003 [P] Write frozen-clock tests for bare HTTPS origin validation, atomic replacement, exact-match renewal, immediate clear, and expiry at 60 seconds in `../zunera-backend/tests/Unit/Access/ActiveTunnelOriginStoreTest.php`.
- [X] T004 [P] Write request-origin tests for allowed `localhost:8001`/`localhost:5173`, active public Host/scheme/listener pairs, expired origin, and spoofed forwarded headers in `../zunera-backend/tests/Unit/Access/AccessOriginResolverTest.php`.
- [X] T005 [P] Write command contract tests for set/renew/clear, malformed origins, stale renewals, and no local-access interruption in `../zunera-backend/tests/Feature/Auth/TunnelOriginCommandsTest.php`.

### Runtime origin and access boundary

- [X] T006 Implement atomic ignored-file storage, origin validation, and 60-second lease checks in `../zunera-backend/app/Services/Access/ActiveTunnelOriginStore.php` and local-origin configuration in `../zunera-backend/config/access.php`; make T003 pass.
- [X] T007 Implement operator-only set, renew, and clear in `../zunera-backend/app/Console/Commands/SetTunnelOrigin.php`, `../zunera-backend/app/Console/Commands/RenewTunnelOrigin.php`, and `../zunera-backend/app/Console/Commands/ClearTunnelOrigin.php`; make T005 pass without an HTTP configuration route.
- [X] T008 Implement request-scoped access and queued-link DTOs in `../zunera-backend/app/Data/Access/AccessContext.php` and `../zunera-backend/app/Data/Access/QueuedLinkOrigin.php`, plus exact local/public resolution in `../zunera-backend/app/Services/Access/AccessOriginResolver.php`; make T004 pass.
- [X] T009 Write HTTP contract tests for unknown/old Host, wrong Origin/Referer, anonymous `401`, invalid CSRF context, host-only cookies, and unchanged auth response shapes in `../zunera-backend/tests/Feature/Auth/AccessOriginContractTest.php`.
- [X] T010 Register early origin validation and request-scoped Sanctum stateful handling in `../zunera-backend/app/Http/Middleware/ValidateAccessOrigin.php` and `../zunera-backend/bootstrap/app.php`; update `../zunera-backend/config/sanctum.php`, `../zunera-backend/config/cors.php`, `../zunera-backend/config/session.php`, and `../zunera-backend/.env.example` for exact origins, host-only cookies, and scheme-derived Secure behavior; make T009 pass without weakening existing auth middleware.

### Gateway and live HTTP proof

- [X] T011 Write a live HTTP smoke harness for local and tunnel listeners, SPA fallback, `/api/*`, `/sanctum/csrf-cookie`, Host rejection, forged forwarded headers, Secure cookie attributes, and real CSRF rejection in `../zunera-backend/tests/Integration/access-gateway-smoke.sh`; assert both published Mailpit ports bind only to loopback and no gateway route serves Mailpit; build the existing `../zunera-frontend/dist/index.html` artifact before running it, without editing frontend source.
- [X] T012 Configure loopback-only gateway ports `8001` and `8002`, bind Mailpit SMTP and UI as `127.0.0.1:1026:1025` and `127.0.0.1:8026:8025`, mount built frontend assets, set separate HTTP/HTTPS FastCGI listener context, and strip forwarded headers in `../zunera-backend/docker/docker-compose.yml` and `../zunera-backend/docker/nginx.conf`; do not proxy Mailpit or expose the API on another public origin, and run T011 against the live stack.

### Existing authentication and queued mail

- [X] T013 [P] Add registration/activation/resend tests for exact local link origin, public link origin at mail send, rotation before send, expired lease, and existing token rules in `../zunera-backend/tests/Feature/Auth/AccountActivationTest.php` and `../zunera-backend/tests/Feature/Auth/RegistrationTest.php`.
- [X] T014 [P] Add recovery/reset tests for those same origin and lease cases plus password-broker event preservation in `../zunera-backend/tests/Feature/Auth/PasswordRecoveryRequestTest.php` and `../zunera-backend/tests/Feature/Auth/PasswordResetTest.php`.
- [X] T015 Pass validated access context from registration and activation resend through `../zunera-backend/app/Http/Controllers/Api/V1/AuthController.php`, `../zunera-backend/app/Services/Authentication/AccountActivationService.php`, and `../zunera-backend/app/Notifications/Auth/AccountActivationNotification.php`; make T013 pass, including operator-visible failure when public origin expires before send.
- [X] T016 Pass validated access context through recovery broker and queued mail in `../zunera-backend/app/Http/Controllers/Api/V1/AuthController.php`, `../zunera-backend/app/Services/Authentication/PasswordRecoveryService.php`, `../zunera-backend/app/Models/User.php`, and `../zunera-backend/app/Notifications/Auth/ResetPasswordNotification.php`; preserve broker events and make T014 pass. T016 follows T015 because both touch `AuthController.php`.
- [X] T017 Add end-to-end queue-context regression cases for local and public requests made concurrently, rotation between enqueue and send, and already-delivered old links requiring a new request in `../zunera-backend/tests/Feature/Auth/QueuedAuthOriginTest.php`.

### Tunnel lifecycle and backend completion

- [X] T018 Write launcher tests using a fake local ngrok agent API for one matching HTTPS endpoint, operator confirmation, renewal at most every 20 seconds, agent exit/status failure, wrong upstream, and clear-on-stop in `../zunera-backend/tests/Integration/run-access-tunnel-test.sh`.
- [X] T019 Implement the operator launcher in `../zunera-backend/scripts/run-access-tunnel.sh`: run ngrok without `--host-header`, confirm its current URL, set/renew only the matching live endpoint, stop renewal on failure, and clear on orderly exit; make T018 pass.
- [X] T020 Extend `../zunera-backend/tests/Feature/Auth/AccessOriginContractTest.php` with ten frozen-clock unexpected-stop cases and immediate-clear/local-continuity checks; add one real 60-second expiry and old-host check to `../zunera-backend/tests/Integration/access-gateway-smoke.sh`.
- [X] T021 Audit request-derived redirects, generated links, and paginator URLs for fixed-local or forged-host output in `../zunera-backend/app/Http/Controllers/Api/V1/FinancialHistoryController.php` and `../zunera-backend/tests/Feature/Auth/AccessOriginContractTest.php`; add focused regression assertions and change only affected URL generation.
- [ ] T022 Run and fix focused backend auth/unit tests and live HTTP scripts for `../zunera-backend/tests/Feature/Auth/`, `../zunera-backend/tests/Unit/Access/`, and `../zunera-backend/tests/Integration/`; compare `../zunera-backend/tests/Performance/AuthenticationLatencyTest.php` with T002 baseline. The numeric p95 comparison remains open.
- [X] T023 Complete backend gate: run full `php artisan test --do-not-cache-result` as `www-data` and `vendor/bin/pint --format=agent` in `../zunera-backend/`; verify the [access contract](contracts/access-origin-contract.md) statuses, auth-mail links, authorization, validation, CSRF, cookie scope, and no new API shape before any frontend task.

**Checkpoint**: Backend contract and security behavior verified. No frontend task starts before T023.

---

## Phase 3: User Story 1 - Use Zunera Locally (Priority: P1) 🎯 MVP

**Goal**: Same built frontend and normal Vite development flow work over local HTTP with tunnel stopped; authorized read/change and session expiry remain correct.

**Independent Test**: With no tunnel, open built app at `http://localhost:8001`, sign in, read a protected page, save one authorized change, sign out, and reject an unauthorized change. Repeat ten times for SC-001.

**Backend prerequisite**: T003–T023 already establish local Host, session, CSRF, gateway, and auth contract.

### Tests for User Story 1

- [X] T024 [P] [US1] Extend `../zunera-frontend/src/services/__tests__/httpClient.spec.js` for relative API and CSRF URLs, 419 retry, local origin preservation, and absence of embedded `localhost:8001` in requests from another page origin.
- [X] T025 [P] [US1] Add isolated local registration/sign-in/protected-change/sign-out and expired-session browser cases in `../zunera-frontend/e2e/authentication-local-access.spec.js`; add dedicated gateway Playwright configuration in `../zunera-frontend/playwright.gateway.config.js` that opens the built app through live gateway port `8001` with the backend running instead of starting Vite; use accessible selectors and real API requests without mocks or a tunnel dependency.

### Implementation for User Story 1

- [X] T026 [US1] Replace absolute `VITE_API_BASE_URL` behavior with same-origin relative transport in `../zunera-frontend/src/services/httpClient.js` and remove the absolute API value from `../zunera-frontend/.env.example`; keep existing CSRF and error contracts and make T024 pass.
- [X] T027 [US1] Proxy both `/api/*` and `/sanctum/csrf-cookie` in `../zunera-frontend/vite.config.js` for development and preview, preserving the browser Host instead of `changeOrigin: true`; verify local `5173` and built gateway `8001` requests.
- [X] T028 [US1] Add session-expiry and recoverable network-state tests in `../zunera-frontend/src/stores/auth/__tests__/sessionStore.session.spec.js` and `../zunera-frontend/src/components/auth/__tests__/SessionExpiryDialog.spec.js`.
- [X] T029 [US1] Keep retry and sign-in navigation on the current local address in `../zunera-frontend/src/stores/auth/sessionStore.js` and `../zunera-frontend/src/components/auth/SessionExpiryDialog.vue`; make T028 pass using existing Element Plus feedback.
- [X] T030 [US1] Run T024, T025, and T028 after `npm run build` creates `../zunera-frontend/dist/index.html`; verify ten local HTTP journeys in `../zunera-frontend/e2e/authentication-local-access.spec.js`, keyboard flow, narrow viewport, and no regression while ngrok is absent.

**Checkpoint**: US1 works independently with the tunnel stopped; backend gate remains green.

---

## Phase 4: User Story 2 - Use Same App Through Temporary External Address (Priority: P1)

**Goal**: One public HTTPS origin serves the same build and existing registration, activation, sign-in, protected change, recovery, and sign-out journeys while local HTTP stays up.

**Independent Test**: Build once, start the tunnel launcher, complete the public journey from a second device, relay activation/recovery links from local Mailpit, rotate the tunnel without rebuilding, and verify local access throughout.

**Backend prerequisite**: T003–T023 already establish active-origin lease, gateway, queued mail, and protected contract.

### Tests for User Story 2

- [X] T031 [P] [US2] Extend `../zunera-frontend/src/services/__tests__/authService.registration.spec.js` and `../zunera-frontend/src/services/__tests__/authService.recovery.spec.js` for relative registration/activation/recovery calls and current-origin retry behavior.
- [X] T032 [P] [US2] Add built-app browser cases for registration/activation, sign-in/protected change, recovery, and sign-out in `../zunera-frontend/e2e/authentication-external-access.spec.js`; use the live gateway tunnel listener with an active simulated public-host lease, the dedicated gateway Playwright configuration from T025, and real API responses without mocks; assert same-origin request paths and no stale-local requests, leaving actual HTTPS and mixed-content proof to T042.

### Implementation for User Story 2

- [X] T033 [US2] Extend `../zunera-frontend/src/components/auth/__tests__/SignInForm.spec.js`, `../zunera-frontend/src/components/auth/__tests__/AccountActivation.spec.js`, and `../zunera-frontend/src/components/auth/__tests__/RecoveryAndResetForms.spec.js` for retry, focus, accessible errors, and unchanged registration/recovery rules.
- [X] T034 [US2] Present recoverable tunnel/session errors in existing `../zunera-frontend/src/components/auth/SignInForm.vue`, `../zunera-frontend/src/components/auth/ActivationPanel.vue`, and `../zunera-frontend/src/components/auth/RecoveryRequestForm.vue`; add pt-BR/en messages in `../zunera-frontend/src/i18n/messages.js` and follow all four `docs/design/` guides from `AGENTS.md`; make T033 pass.
- [X] T035 [US2] Run T031–T034 with `../zunera-frontend/e2e/authentication-external-access.spec.js`; verify the same `../zunera-frontend/dist/index.html` artifact works locally and through simulated public Host with no frontend rebuild and no second public API address.

**Checkpoint**: US2 works through one public origin, with Mailpit operator relay and fresh-link request after rotation; local US1 remains green.

---

## Phase 5: User Story 3 - Reject Forged Request Origin Details (Priority: P2)

**Goal**: Host, Origin/Referer, forwarded headers, and redirect query inputs cannot change trusted origin or authorize a protected action.

**Independent Test**: Run backend hostile-request matrix from T009/T020 plus browser attempts with external or protocol-relative post-login redirect and invalid CSRF; observe no protected disclosure, mutation, or attacker-origin navigation.

**Backend prerequisite**: T003–T023 already implement and test server-side spoofing defenses before the browser sees the tunnel.

### Tests for User Story 3

- [X] T036 [P] [US3] Add hostile absolute, protocol-relative, encoded, and stale tunnel post-login redirect cases in `../zunera-frontend/src/components/auth/__tests__/SignInForm.spec.js`.
- [X] T037 [P] [US3] Extend `../zunera-frontend/e2e/authentication-security-accessibility.spec.js` for hostile redirect, unauthenticated page, failed protected change, keyboard, 320px viewport, and 200% zoom checks.

### Implementation for User Story 3

- [X] T038 [US3] Accept only internal route destinations after sign-in in `../zunera-frontend/src/components/auth/SignInForm.vue` and `../zunera-frontend/src/router/authGuard.js`; preserve legitimate return-to-page behavior and make T036 pass.
- [X] T039 [US3] Run T036/T037 and re-run the hostile Host/forwarded-header contract cases in `../zunera-backend/tests/Feature/Auth/AccessOriginContractTest.php`; verify forged inputs cause zero protected records, zero mutations, and zero attacker-origin redirects.

**Checkpoint**: US3 security matrix passes; US1 and US2 still work.

---

## Phase 6: Polish & Cross-Cutting Verification

**Purpose**: Document the operator flow and prove all measurable outcomes against one built artifact.

- [X] T040 [P] Update local/tunnel setup and no-public-Mailpit guidance in `../zunera-backend/README.md`, `../zunera-backend/.env.example`, `../zunera-frontend/README.md`, and `specs/025-support-local-external-access/quickstart.md`; keep credentials and active tunnel URLs out of Git.
- [ ] T041 Run backend full tests and Pint including `../zunera-backend/tests/Feature/Auth/AccessOriginContractTest.php`, plus frontend `npm run test:unit -- --run`, `npm run build`, `npm run lint`, and Playwright `../zunera-frontend/e2e/authentication-local-access.spec.js`, `../zunera-frontend/e2e/authentication-external-access.spec.js`, and `../zunera-frontend/e2e/authentication-security-accessibility.spec.js`; run the gateway browser suites with `../zunera-frontend/playwright.gateway.config.js` while keeping existing Vite browser suites on their current configuration; resolve only feature-related failures and compare local auth p95 to T002. The numeric p95 comparison remains open.
- [ ] T042 Perform live ngrok and second-device acceptance from `specs/025-support-local-external-access/quickstart.md`; record 10 local and 10 public runs, three start/stop cycles, one rotation, Mailpit relay, actual HTTPS and absence of mixed-content or stale-local requests, cookie/network checks, and the 60-second crash-expiry matrix in `specs/025-support-local-external-access/acceptance-results.md`. Second-device activation and recovery links remain open.
- [X] T043 Check SC-001 through SC-007 against `specs/025-support-local-external-access/spec.md` and `specs/025-support-local-external-access/acceptance-results.md`; record unmet manual criteria honestly, confirm no new package/secret or unrelated refactor, and leave `../zunera-frontend/Jenkinsfile` untouched.

---

## Dependencies & Execution Order

### Phase dependencies

```text
Phase 1 setup → Phase 2 complete backend gate → Phase 3 US1 → Phase 4 US2 → Phase 5 US3 → Phase 6 final checks
```

- Phase 2 blocks all frontend story tasks. T003/T004/T005 can be written in parallel; their implementation tasks then follow the relevant tests. T013/T014 can be written in parallel, while T015 precedes T016 because both change `AuthController.php`.
- US1, US2, and US3 are independently testable journeys. The shared HTTP client from US1 is required for US2. US3 uses the sign-in form from US2, so implement in listed order even though isolated tests can be prepared in parallel after T023.
- T042 needs the completed backend, built frontend, operator launcher, and an authorized live ngrok account. Automated T003–T041 still provide evidence when a real tunnel or second device is unavailable; record the manual gap in T043.

### Story-to-backend traceability

| Story | Backend foundation tasks | Independent outcome |
| --- | --- | --- |
| US1 local access | T009–T012, T020–T023 | Local HTTP auth/read/change works with tunnel stopped |
| US2 external access | T003–T023 | Current public HTTPS host, leased trust, queued links, and local continuity work |
| US3 spoof rejection | T004, T009–T012, T020–T023 | Forged headers and third-party origins cannot alter trusted behavior |

### Within each story

- Write focused tests first where practical; run them after implementation and before the story checkpoint.
- Keep frontend transport in services, shared session state in Pinia, UI feedback in existing Element Plus auth components, and server-side origin decisions in backend services/middleware.
- Preserve current API endpoint and response shapes; do not start a frontend task before T023.

### Parallel opportunities

- **Foundation**: T003, T004, and T005 are independent test files; T013 and T014 cover separate auth journeys. T018 launcher tests can be prepared while mail implementation is underway.
- **US1**: T024 transport tests and T025 browser journey tests use separate files after T023.
- **US2**: T031 auth-service tests and T032 browser journey tests use separate files after T023.
- **US3**: T036 redirect unit tests and T037 browser security tests use separate files after US2.

## Parallel Example: User Story 1

```text
Task: T024 — ../zunera-frontend/src/services/__tests__/httpClient.spec.js
Task: T025 — ../zunera-frontend/e2e/authentication-local-access.spec.js
```

## Parallel Example: User Story 2

```text
Task: T031 — ../zunera-frontend/src/services/__tests__/authService.registration.spec.js and authService.recovery.spec.js
Task: T032 — ../zunera-frontend/e2e/authentication-external-access.spec.js
```

## Parallel Example: User Story 3

```text
Task: T036 — ../zunera-frontend/src/components/auth/__tests__/SignInForm.spec.js
Task: T037 — ../zunera-frontend/e2e/authentication-security-accessibility.spec.js
```

## Implementation Strategy

1. Complete setup and the feature-wide backend gate. This closes the shared security and API contract before any browser transport change.
2. Deliver US1 as the MVP: local HTTP works without ngrok. Run its independent tests before US2.
3. Deliver US2 on the same build with an operator-confirmed public origin and 60-second lease. Run simulated browser checks, then the live second-device acceptance when available.
4. Deliver US3 hostile-input checks and frontend redirect protection, then run cross-story regression and acceptance.
5. Record actual manual outcomes and any gap in `specs/025-support-local-external-access/acceptance-results.md`; task completion requires passing the relevant automated gate and a truthful manual record.

## Notes

- `[P]` means separate files and no shared incomplete dependency at the point parallel work begins.
- Backend and frontend feature branches must match specs branch before editing either app.
- No commit, tag, push, deployment, or unrelated refactor is part of this task list.

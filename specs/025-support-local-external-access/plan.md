# Implementation Plan: Support Local and External Zunera Access

**Branch**: `025-support-local-external-access` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)\
**Input**: Feature specification from `specs/025-support-local-external-access/spec.md`

**Branch Coordination**: `025-support-local-external-access` is active in specs, backend, and frontend. The frontend's pre-existing untracked `Jenkinsfile` is outside this feature and is left untouched.

## Summary

Serve one frontend build and the existing API/CSRF paths from a local gateway that also receives one temporary ngrok tunnel. Keep local HTTP available while the tunnel is absent or rotates. Replace the build-time localhost API address with same-origin requests. Validate the exact operator-set public origin under a renewable 60-second trust lease, ignore spoofed forwarded headers, issue scheme-appropriate host-only cookies, and carry validated access context into queued activation and recovery links. Implement and test the backend contract and gateway before frontend transport and auth UX changes.

## Technical Context

**Language/Version**: PHP `^8.3` (Docker image PHP 8.5) / Laravel `^13.17`; JavaScript / Vue `^3.5.40`, Vite `^8.1.5`\
**Primary Dependencies**: Existing Sanctum 4 session auth, Laravel queue/notifications, Nginx Docker gateway, Axios 1.19, Pinia 4, Vue Router 5, Element Plus 2.14, ngrok agent for manual remote testing\
**Storage**: Existing MySQL sessions/users/tokens in development and SQLite tests; one ignored runtime file for current tunnel origin and lease expiry; no migration\
**Testing**: Backend PHPUnit feature/unit and live HTTP gateway/CSRF checks; frontend Vitest service/store and isolated Playwright auth journeys; Pint, frontend lint, one manual second-device ngrok check\
**Target Platform**: Existing Linux Docker development stack; local HTTP browser and temporary public HTTPS browsers, including narrow screens\
**Project Type**: Full-stack web app with Laravel API, Vue SPA, and one local gateway\
**Performance Goals**: No more than 10% p95 regression in existing local authentication latency fixture from origin validation, excluding variable ngrok network time; satisfy spec SC-003 two-minute rotation and SC-005 fifteen-minute setup outcomes\
**Constraints**: No new packages, secrets, production deployment, public Mailpit tunnel, wildcard credentialed origins, or changes to registration rules; preserve existing auth response shapes and local development flow; one built artifact for both accepted addresses; stale public trust expires within 60 seconds\
**Scale/Scope**: One local built-app origin, existing local Vite development origin, and one active operator-set public HTTPS origin at a time; existing users/sessions; no production traffic target

## Delivery Scope and Order

1. **Backend** (`../zunera-backend`) — Define the access contract; configure loopback local/tunnel listeners and built-asset gateway; add operator-only active-origin lease management, early host/origin validation, scheme-correct session and CSRF behavior, and request-scoped queued auth links. Keep controllers thin and existing auth services authoritative. Finish authorization, validation, contract/security tests, and live gateway/CSRF checks before frontend implementation starts.
2. **Frontend** (`../zunera-frontend`) — Consume the settled same-origin contract through the shared Axios service; proxy both API and CSRF paths for Vite development; keep route navigation and auth links on the current origin; use existing auth store and Element Plus states for actionable errors. Verify one build through both gateway listeners with Vitest, isolated Playwright, lint, and a manual ngrok journey after backend gates pass.

## Constitution Check

*Gate evaluated before Phase 0 research and again after Phase 1 design: PASS. No exception is needed.*

- [x] Existing auth Form Requests validate inputs; early access-origin middleware validates Host, scheme, and Origin/Referer; existing protected route middleware and API Resources remain. No uploads.
- [x] Backend access/HTTP contract, authorization, validation, gateway, and tests precede frontend changes; frontend consumes that contract.
- [x] Feature branch name matches in specs, backend, and frontend repositories.
- [x] Access-origin decisions live in `App\Services\Access`; auth mail changes stay in existing authentication services. A small request/queue DTO carries multi-field origin context. Direct config/file access suffices; no repository or global state.
- [x] Vue uses Composition API and current auth components; Axios service owns transport, Pinia owns shared session state, Element Plus owns feedback/forms, and Tailwind owns layout. No new shared visual pattern.
- [x] Backend feature/unit, gateway/CSRF, and auth-contract coverage precede frontend service/store and isolated Playwright journeys. Real-tunnel browser checks cover the path simulations cannot.
- [x] Exact host matching, header spoofing, HTTPS-only public cookies, per-origin mail links, 60-second runtime trust expiry, private data, and scope constraints are recorded in research, data model, contract, and quickstart.
- [x] No constitution exception or new package is required.

## Design

### Backend sequence

1. Add one Docker Nginx gateway that serves `../zunera-frontend/dist` plus `/api/*` and `/sanctum/csrf-cookie` from the existing Laravel app. Bind local and tunnel ingress to loopback on separate ports (planned `8001` local and `8002` tunnel). The tunnel listener sets trusted HTTPS FastCGI context after ngrok TLS termination; the local listener sets HTTP. Both preserve original Host but discard user-supplied forwarded host/protocol/IP values. Keep Vite development on `5173` and backend API reachability on `8001`.
2. Add `access:tunnel:set`, `access:tunnel:renew`, and `access:tunnel:clear` operator commands. Validate a bare HTTPS public origin and write it with a 60-second expiry atomically to ignored backend runtime storage. Add an operator-run launcher that starts ngrok without `--host-header`, shows the assigned address for operator confirmation, checks its local agent API for the matching live endpoint, sets that address, and renews at least every 20 seconds while it remains live. A stopped agent or failed check halts renewal; clear revokes immediately. Read only unexpired values per request/job so rotation needs no frontend build or local stack restart. No HTTP mutation endpoint or database migration.
3. Add an early `AccessOrigin` service/middleware that validates the exact Host/scheme/listener pair and nonempty Origin/Referer on credentialed requests. Whitelist only local loopback origins and the current tunnel origin; derive the current stateful request origin before Sanctum processing. Do not trust `X-Forwarded-Host` or all-proxy configuration. Keep CORS restricted to explicit local development origins; same-origin public requests need no CORS allowance. Retain existing Form Requests, auth middleware, rate limits, resources, and error shapes.
4. Set host-only session cookies with scheme-derived Secure behavior: local HTTP remains usable and the public HTTPS listener issues Secure session/XSRF cookies. Test independent browser-host cookie scope, login/session expiry/logout, registration/activation/recovery, protected read/change, cross-origin rejection, forged headers, old tunnel host, gateway behavior, immediate clear, and expiry within 60 seconds of an unexpected stop. Use a live HTTP harness for CSRF and cookie assertions because Laravel's test mode can bypass CSRF middleware.
5. Resolve auth mail links from validated access context before/after queueing. Carry exact local origin for local registration/resend/recovery; carry external mode and resolve the active unexpired public origin when the worker renders mail. If cleared or expired, do not send a wrong-origin link; expose operator-visible failure and allow existing resend/recovery. Previously delivered old-address links require a fresh request at the new address. Preserve token expiry, one-use behavior, and password broker events. Test rotation between queue and send without reloading the worker.
6. Audit absolute backend redirects and generated API links for fixed local URLs. Keep request-derived pagination and other responses on the validated origin. Confirm existing public API request and response shapes are unchanged.

### Frontend sequence

1. Remove the build-time absolute `VITE_API_BASE_URL` behavior from `src/services/httpClient.js`; send all existing auth and financial requests to relative `/api/*` and `/sanctum/csrf-cookie` paths. Keep the CSRF bootstrap and 419 retry contract. Prevent an absolute environment override from reintroducing localhost or a stale tunnel URL into the build.
2. Update `vite.config.js` development/preview proxy for both paths and preserve the browser Host for local development instead of `changeOrigin: true`. The built app used for live acceptance is served by the Docker gateway; Vite preview remains a fast automated build check.
3. Reuse the existing auth views, `sessionStore`, router guard, and Element Plus form/alert components. Show recoverable network/session errors on the current address. Validate any post-sign-in redirect target as an internal route before navigation. Follow `docs/design/design-foundation.md`, `app-shell.md`, `navigation.md`, and `components.md` for labels, focus, accessible errors, responsive layout, 200% zoom, and pt-BR/en text.
4. Extend service/store tests for same-origin URL resolution, CSRF endpoint and retry, host-scoped behavior, and blocked stale/foreign redirects. Add isolated Playwright registration/activation, sign-in/protected-change/logout, and recovery journeys against the built same-origin gateway. Run the real temporary ngrok manual matrix from a second device, using local Mailpit for links and no second public tunnel.

## Project Structure

### Documentation (this feature)

```text
specs/025-support-local-external-access/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── contracts/access-origin-contract.md
├── quickstart.md
└── tasks.md                       # Created later by /speckit-tasks
```

### Source Code (sibling repositories)

```text
../zunera-backend/
├── docker/{docker-compose.yml,nginx.conf}
├── scripts/run-access-tunnel.sh      # Operator launcher and lease renewal
├── bootstrap/app.php
├── config/{session,sanctum,cors}.php
├── app/Console/Commands/           # Operator tunnel-origin commands
├── app/Http/Middleware/             # Early access-origin validation
├── app/Services/Access/             # Origin resolver and runtime config
├── app/Services/Authentication/     # Existing activation/recovery services
├── app/Notifications/Auth/          # Existing queued link notifications
└── tests/{Feature,Unit}/Auth/       # Boundary, contract, queue, gateway cases

../zunera-frontend/
├── vite.config.js
├── .env.example
├── README.md
├── src/services/{httpClient.js,__tests__/}
├── src/stores/auth/
├── src/views/auth/
├── src/components/auth/
├── src/router/
└── e2e/authentication-*.spec.js
```

**Structure Decision**: Extend existing authentication and transport folders. Keep operator/runtime access state in backend ownership and presentation in existing frontend auth components. No unrelated financial feature refactor.

## Phase Outputs and Gates

- **Phase 0**: [research.md](research.md) records gateway, trust, cookie, runtime-origin lease, queued-link, and verification decisions, rationale, alternatives, and evidence. All planning unknowns are resolved.
- **Phase 1**: [data-model.md](data-model.md), [access contract](contracts/access-origin-contract.md), and [quickstart.md](quickstart.md) define state, boundary behavior, operator commands, and local/real-tunnel acceptance. The `AGENTS.md` active-plan reference is updated.
- **Phase 2**: `/speckit-tasks` creates dependency-ordered backend-first tasks with focused verification. Application edits and execution of acceptance tests occur during implementation, not this planning command.

## Complexity Tracking

No constitution exceptions. A two-listener gateway, one ignored runtime-origin lease file, and an operator launcher are needed to keep local HTTP and public HTTPS active together without trusting client-controlled forwarded headers, retaining stale origin trust after an unexpected ngrok stop, or restarting local access when ngrok rotates.

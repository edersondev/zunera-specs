# Quickstart: Verify Local and Temporary External Access

**Status**: Implemented and live-tested with three ngrok cycles; keep the tunnel stopped after testing.\
**Spec**: [spec.md](spec.md)\
**Contract**: [contracts/access-origin-contract.md](contracts/access-origin-contract.md)

## Prerequisites

- Backend and frontend repositories are on `025-support-local-external-access`.
- Existing Docker stack, frontend dependencies, browser tests, and ngrok agent are available. No new application package is required.
- Confirm the active backend `.env` sends auth mail to `mailpit:1025` before registering fixture accounts. The example uses Mailpit, but an existing private `.env` can select another SMTP server.
- Use fixture accounts and test financial data. Keep ngrok Full Capture off; it can retain passwords, tokens, and private request data.
- Tunnel credentials stay in the operator's local ngrok configuration, never in Git or the frontend build.

## Build once and verify local HTTP

From `../zunera-frontend/`, run `npm run build` once. From `../zunera-backend/`, start the existing Docker stack with `./start.sh`. The implemented gateway serves that build at `http://localhost:8001`; API and CSRF paths share that origin. The normal Vite development address at `http://localhost:5173` remains available for editing.

With no tunnel running, open the built app locally. Register or sign in, load an authenticated page, save an authorized profile change, and sign out. Verify the browser requests `/api/*` and `/sanctum/csrf-cookie` on the local origin and that the URL does not move to a public host. A bad or expired session must not save a change.

## Start one public tunnel

From `../zunera-backend/`, run the operator launcher:

```bash
./scripts/run-access-tunnel.sh
```

The launcher starts `ngrok http 8002` without `--host-header`, shows the assigned `https://...` address, and asks the operator to confirm it. It verifies that the ngrok local agent reports one live HTTPS endpoint forwarding to the tunnel listener, then sets the exact address and renews its trust lease at least every 20 seconds while the endpoint remains live. It must reject a path, wildcard, IP address, HTTP URL, or mismatch with the live endpoint. A 60-second lease expires if the agent stops or its status cannot be checked; stopping the launcher clears trust immediately when possible. This needs no frontend rebuild or local stack restart. The tunnel exposes the app gateway only; do not expose Mailpit or a second API address.

From a second device, open the public HTTPS address. Register a fixture account, sign in, load an authenticated page, save a profile change, and sign out. Inspect browser network and cookie views: all app/API/CSRF requests use the one public HTTPS origin; session and XSRF cookies are host-only and Secure; no mixed-content, blocked-cookie, or cross-origin error appears. Local HTTP must still work during this journey.

The development stack sends auth mail to Mailpit, whose UI remains local at `http://localhost:8026`. The operator can read an activation or password-recovery link there and open it on the second device. Both links must use the active public HTTPS address. The tunnel alone does not deliver mail to a remote inbox.

## Rotate and stop

Start the launcher again after ngrok stops or the address changes, confirm the new address, and do not rebuild the frontend. Sign in at the new address; verify the old address is no longer accepted as a credentialed origin and local HTTP still works. If a link was already delivered for an expired tunnel, request a fresh activation or recovery link from the new address and have the operator relay it from local Mailpit.

When stopping the tunnel, clear the active address:

```bash
docker exec -u www-data zunera-backend-app-1 php artisan access:tunnel:clear
```

Stop ngrok and repeat the local sign-in, protected read/change, and sign-out journey. The gateway and backend must not need a restart. If ngrok stops unexpectedly and clear does not run, confirm the old public origin loses trusted status within 60 seconds of its last renewal; the operator can also clear it immediately.

## Automated checks during implementation

- Backend: run focused origin/auth feature and unit tests inside `zunera-backend-app-1` as `www-data` with `php artisan test --do-not-cache-result`, then the full backend suite and Pint. Include live HTTP integration for CSRF, cookie, and gateway checks; ordinary Laravel unit requests do not prove CSRF enforcement.
- Frontend: run `npm run test:unit -- --run`, `npm run build`, and `npm run lint:check` from `../zunera-frontend/`. With the backend running and auth mail routed to Mailpit, run `npm run test:e2e -- --config=playwright.gateway.config.js e2e/authentication-local-access.spec.js e2e/authentication-external-access.spec.js e2e/authentication-security-accessibility.spec.js`. The gateway browser suites use installed system Chrome and the built artifact. The existing Playwright configuration still runs Vite-based suites.
- For an authorized live HTTPS browser run, set `GATEWAY_PUBLIC_ORIGIN` to the currently confirmed ngrok HTTPS origin and run `npm run test:e2e -- --config=playwright.gateway.config.js e2e/authentication-external-access.spec.js`. The test reads local Mailpit, so use fixture accounts and ensure the auth worker sends to Mailpit. Do not commit the active origin or credentials.
- Security matrix: unknown/old Host, forged forwarded headers, wrong Origin/Referer, missing valid session/CSRF context, tunnel rotation while mail is queued, immediate clear, 60-second lease expiry after a simulated crash, and local access after tunnel shutdown. Assert no protected record disclosure or mutation.
- Manual: complete the live ngrok flow from a second device, repeat local access before/during/after three tunnel cycles, and check both activation and recovery links. Record actual browser and tunnel results; simulated tests alone do not satisfy the public HTTPS acceptance criteria.

This is a temporary remote-testing setup. Production hosting, public Mailpit access, and new registration rules are outside this feature.

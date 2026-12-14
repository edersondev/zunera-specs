# Research: Local and External Zunera Access

**Date**: 2026-12-14\
**Spec**: [spec.md](spec.md)

## Decision 1: One origin per browser journey

**Decision**: Serve one built Vue artifact and the existing `/api/*` and `/sanctum/csrf-cookie` routes through one local gateway. The local browser uses `http://localhost:8001`; ngrok forwards one public HTTPS address to a separate loopback-only gateway listener. Keep Vite's development server at `localhost:5173` for normal editing, with both API and CSRF paths proxied there. Use relative URLs in the shared frontend HTTP client.

**Rationale**: The current frontend embeds `http://localhost:8001` through `VITE_API_BASE_URL`, which points a remote browser at its own machine. Vite replaces build environment values at build time. A same-origin request path works with one artifact and avoids public cross-origin credentials. The backend Docker Nginx already exists and can serve the built assets without a new package. Existing local API access on port 8001 remains available.

**Alternatives considered**: Two public tunnels require cross-site cookie and CORS policy and contradict the one-address clarification. Runtime frontend configuration adds a second mutable address source. Using the Vite preview server as the permanent gateway leaves proxy trust and host forwarding in a development tool; it remains useful for automated build checks, while the Docker gateway owns live acceptance.

**Evidence**: `../zunera-frontend/src/services/httpClient.js`, `../zunera-frontend/vite.config.js`, `../zunera-frontend/.env.example`, `../zunera-backend/docker/nginx.conf`; [Vite environment behavior](https://vite.dev/guide/env-and-mode), [Vite preview proxy](https://vite.dev/config/preview-options).

## Decision 2: Classify access at the gateway, not from client headers

**Decision**: Bind local and tunnel ingress ports to `127.0.0.1`; route both to the same Nginx container and built app. The local listener sets HTTP request context; the tunnel listener sets HTTPS context for FastCGI. Strip incoming forwarded host, protocol, and client-IP headers before PHP and set required trusted server parameters from the listener. Preserve the request `Host` for exact host validation. Never let `X-Forwarded-Host` choose links, redirects, cookie policy, or authorization.

**Rationale**: ngrok terminates public TLS and forwards HTTP locally. It appends its own `X-Forwarded-Proto` value after client-supplied values, and `X-Forwarded-Host` may itself contain client input. The current Nginx config accepts every host and port 8001 is published on all host interfaces. Separate listeners remove ambiguity about the public scheme and keep direct LAN traffic out. A forged forwarded header on the local listener cannot make a local request appear to be a trusted HTTPS tunnel request.

**Alternatives considered**: Trusting all proxies or using the first forwarded protocol value permits spoofing. Trusting ngrok source IP inside PHP is unreliable when the agent forwards through host/Docker networking. Parsing a forwarded header chain is unnecessary with dedicated listeners.

**Evidence**: `../zunera-backend/docker/docker-compose.yml`, `../zunera-backend/docker/nginx.conf`; [ngrok HTTP endpoint headers and TLS](https://ngrok.com/docs/gateway/endpoints/http), [Nginx FastCGI parameters](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html).

## Decision 3: Exact active tunnel address, changed without application restart

**Decision**: Add operator-only commands to set, renew, or clear the current HTTPS tunnel origin. Validate a bare public HTTPS origin with no credentials, path, query, fragment, or wildcard. Store the origin and a 60-second expiry in an ignored runtime file under backend `storage/app/private/`, replacing it atomically. An operator-controlled launcher starts ngrok, shows the assigned address for operator confirmation, checks its local agent API for the matching live endpoint, and renews the lease at least every 20 seconds; a stopped agent or unavailable API halts renewal. Read the current unexpired value at each relevant HTTP request and queued mail send. Match the full scheme, host, and allowed port exactly; keep a fixed local host list separately. Missing, invalid, or expired state fails external access closed within 60 seconds of the last renewal while local access continues. The clear command revokes immediately. Do not add a public configuration endpoint or a database migration.

**Rationale**: The operator agreed to set the address at tunnel start and require automatic expiry after an unexpected stop. A renewable runtime lease lets the address rotate without rebuilding Vue, restarting the local stack, or changing secrets. It gives HTTP workers and the long-lived mail worker the same current value. Exact matching prevents another ngrok tenant's hostname from becoming a credentialed origin, while expiry prevents stale trust after the agent exits.

**Alternatives considered**: A wildcard `*.ngrok-free.app` origin trusts unrelated tunnels. A nonexpiring runtime value remains trusted after an unexpected stop. A fixed environment value needs process reloads and can interrupt local access. A database table or cache entry adds persistence complexity for one operator-selected value; a cache clear could silently remove it.

**Evidence**: Clarifications in [spec.md](spec.md); backend `storage/app/private/.gitignore` already ignores runtime files; [ngrok local agent API](https://ngrok.com/docs/gateway/agent/api) lists the active endpoint URL and upstream without a cloud API key.

## Decision 4: Backend origin and session contract

**Decision**: Resolve each request to either an exact allowed local HTTP origin or the exact configured public HTTPS origin before session-aware API processing. Reject unknown Host and mismatched nonempty Origin/Referer; retain existing route authentication, authorization, rate limits, and CSRF checks. Keep session cookies host-only. Make session and XSRF cookie `Secure` behavior follow the trusted request scheme: HTTPS at the tunnel listener, HTTP at the local listener. Keep the public route same-origin; do not add a wildcard CORS exception. Preserve existing API request and response shapes.

**Rationale**: Existing `SESSION_SECURE_COOKIE=false` is wrong for the public HTTPS path, while globally forcing `true` would break plain local HTTP. Current Sanctum and CORS config names local origins only. The origin resolver gives all security-sensitive behavior one validated source of truth. Request-local scheme classification avoids changing application-wide `APP_URL` when the tunnel starts.

**Alternatives considered**: One global `FRONTEND_URL`, `SESSION_DOMAIN`, or `SESSION_SECURE_COOKIE` value cannot satisfy both origins. Cross-site cookie settings are unnecessary for a same-origin gateway. Arbitrary request `Host` or forwarded headers are not sufficient proof of origin.

**Evidence**: `../zunera-backend/bootstrap/app.php`, `config/{cors,sanctum,session}.php`, `.env.example`; [Laravel trusted hosts and proxies](https://laravel.com/docs/13.x/requests), [Laravel Sanctum SPA authentication](https://laravel.com/docs/13.x/sanctum).

## Decision 5: Queued account links retain validated access context

**Decision**: Registration, activation resend, and password recovery capture a validated access descriptor before queueing mail. For a local request, retain its exact approved local origin. For an external request, retain only the external mode and resolve the current unexpired operator-set public origin when the queued notification renders. If external origin has been cleared or expired, do not fall back to a local link; fail visibly to the operator and let the user resend after a new tunnel starts. Already-delivered links to an old address require a fresh request on the new address. Existing token lifecycle and mail event behavior stay intact.

**Rationale**: Both queued notifications currently call `config('app.frontend_url')` inside `toMail()`, so they always produce one fixed address and may run after a tunnel address changes. Capturing local origin keeps local gateway and Vite development links correct. Resolving external origin at send time prevents a pending message from using the previous tunnel URL. No new table is needed; the descriptor travels in the queued job payload.

**Alternatives considered**: Capturing a literal external URL at request time goes stale if the tunnel rotates before delivery. Mutating global `FRONTEND_URL` breaks simultaneous local links. Sending a local fallback after tunnel loss misdirects remote users. Replacing the password broker callback must preserve its existing event contract.

**Evidence**: `../zunera-backend/app/Notifications/Auth/{AccountActivationNotification,ResetPasswordNotification}.php`, `app/Services/Authentication/{AccountActivationService,PasswordRecoveryService}.php`, `app/Models/User.php`.

## Decision 6: Verification and operating boundary

**Decision**: Run backend feature and unit tests for origin resolution, lease renewal/expiry, cookie attributes, unchanged auth contracts, mail job serialization, rotation, and rejection cases; use live HTTP integration for CSRF and gateway behavior. Extend frontend service tests and isolated Playwright journeys for relative requests and auth flows, then run a real-ngrok manual check from a second device. Use fixture accounts; the operator relays local Mailpit activation/recovery links to the remote tester. Keep ngrok Full Capture off for financial or credentialed test data.

**Rationale**: Laravel's CSRF middleware can bypass checks in unit tests, so a normal `postJson` assertion alone does not prove browser CSRF enforcement. Simulated proxy tests cannot prove live TLS termination or browser cookie handling. Mailpit is local only and tunneling the app does not deliver mail to a remote inbox. Existing auth UI, store, and Element Plus patterns can carry retry feedback without new controls. Follow `docs/design/design-foundation.md`, `app-shell.md`, `navigation.md`, and `components.md`.

**Alternatives considered**: Relying only on mocked or backend tests misses mixed content, cookie, and proxy failures. Exposing Mailpit through a second tunnel would violate the one-address clarification and leak test mail. Turning on full traffic capture can store tokens and private data.

**Evidence**: `../zunera-backend/tests/Feature/Auth/`, `../zunera-frontend/e2e/authentication-*.spec.js`, `../zunera-frontend/src/services/__tests__/httpClient.spec.js`, `../zunera-frontend/playwright.config.js`; [ngrok traffic inspection](https://ngrok.com/docs/obs/traffic-inspection/http-requests).

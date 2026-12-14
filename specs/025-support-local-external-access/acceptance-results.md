# Acceptance Results: Local and External Access

## Baseline (2026-12-14)

- Branch `025-support-local-external-access` active in all three repositories; frontend's pre-existing untracked `Jenkinsfile` untouched.
- Backend auth feature suite and `AuthenticationLatencyTest.php`: 34 passed, 187 assertions, 3.52 seconds.
- Latency fixture: 10 warmups, concurrency 5, 100 measured actions, client monotonic timing through complete response body. Its existing `scripts/auth-performance-smoke.sh` prints the profile but does not execute requests or report p95. A numeric 10% p95 comparison remains unmeasured.

## Automated verification (2026-12-14)

- Backend: 1,446 tests passed, 61,779 assertions after the tunnel cleanup review fix; Pint passed. The focused access-origin contract passed with 76 assertions after adding ten independent frozen-clock crash-expiry cycles.
- Frontend: 177 Vitest files and 690 tests passed after the auth recovery review fixes; `npm run lint` passed with three skip warnings for gateway-only cases; `npm run build` passed. Vite development and preview proxies returned 401 for unauthenticated API session requests and 204 for CSRF bootstrap while preserving their respective `localhost:5173` and `localhost:4173` Hosts.
- Built gateway browser suites: 18/18 passed. Ten consecutive local HTTP runs completed registration, activation, sign-in, protected dashboard read, authorized profile change, sign-out, denied unauthorized profile change, and re-entry confirming the original name. The local lease was cleared after the simulated public suite, so these runs had no active public origin.
- One simulated public-host browser run completed registration, activation from a Mailpit link, sign-in, protected profile change, sign-out, password recovery from a Mailpit link, and sign-in again with the same built artifact. Browser API and CSRF paths stayed under `https://simulated.ngrok-free.app`; Node relayed them to the live gateway listener at port 8002. A simulated rotation rejected the old host's API with HTTP 400 while local access returned HTTP 200. This relay does not prove actual public TLS, second-device reachability, or real ngrok behavior.
- Host, forwarded-header, Origin/Referer, secure host-only cookie, queued-link, and paginator contract tests passed. A real same-origin browser PATCH with an invalid CSRF token returned 419 and left the profile unchanged. Laravel's default same-origin request-forgery shortcut had initially allowed that PATCH; `RequireCsrfToken` now requires token comparison on stateful API requests.
- Gateway smoke passed for local/public listener separation, secure versus local cookies, CSRF, Host validation, and local-only Mailpit; its 61-second expiry mode passed earlier in implementation. The fake-agent launcher integration passed.
- The active private backend `.env` selects Gmail SMTP. Browser fixture mail was confined to Mailpit by stopping the normal auth-mail worker and starting a temporary worker with Mailpit-only environment variables. The `.env` was not edited. The temporary worker was stopped and the normal worker restored after automated acceptance.

## Live ngrok acceptance (2026-12-14)

- Three launcher start/stop cycles completed. Each cycle received a distinct public HTTPS address and renewal ran while active. Stopping cleared trust immediately. Old public Hosts returned HTTP 400 at the tunnel listener; local HTTP remained available. No active tunnel URL or credential was saved in Git.
- First public address: one complete real HTTPS browser journey with registration, Mailpit activation relay, sign-in, protected profile change, sign-out, Mailpit recovery relay, reset, and sign-in; then nine more consecutive real HTTPS registration, activation, sign-in, protected read/change, and sign-out journeys. All 10 passed with the same frontend build used for local tests.
- Rotated address: complete public auth and recovery journey passed in 9.7 seconds of browser test time after confirmation, within the two-minute limit. The former Host returned HTTP 400, the new address returned HTTP 200 with valid TLS, and local HTTP returned HTTP 200. Third address also returned HTTP 200 with valid TLS. The frontend was not rebuilt between addresses.
- Third address: nine further real HTTPS browser journeys passed with explicit per-run checks for Secure host-scoped session and XSRF cookies, public-origin API/CSRF paths, no HTTP mixed-content requests, and simultaneous local HTTP reachability. Direct public CSRF response returned 204; cookie inspection showed Secure attributes and no Domain attribute. TLS verification returned 0.
- User confirmed on a second device that the public sign-in page loaded over HTTPS without browser errors, then signed in to a disposable fixture account, opened the dashboard, changed the profile, and signed out successfully.
- Local browser journeys passed during the first and third live tunnel cycles and again after all three stopped. The final public Host returned HTTP 400 after shutdown while local API returned its expected unauthenticated HTTP 401. A live gateway 61-second lease-expiry smoke passed after the tunnel cycles.
- Fixture mail again used a temporary Mailpit-only worker. It was stopped and the original worker restored after live acceptance; the private `.env` and pre-existing frontend `Jenkinsfile` were untouched.

## Success criteria

| Criterion | Result |
| --- | --- |
| SC-001 | Passed: 10/10 local browser journeys, including denied unauthorized change. |
| SC-002 | Passed: 10/10 consecutive real HTTPS browser journeys on first address, nine further cookie/network-checked runs on third address, and one user-confirmed second-device account journey. No observed mixed-content, cookie, or cross-origin error. |
| SC-003 | Passed: three live start/stop cycles, distinct address rotation, full new-address auth in under two minutes, and local access before/during/after. |
| SC-004 | Passed automated matrix: unauthorized requests, forged origins, invalid CSRF, and attacker redirects were rejected without mutation or disclosure. |
| SC-005 | Partially proved: operator quickstart worked during live setup; an end-to-end 15-minute timed setup from a fresh environment was not measured. |
| SC-006 | Partially proved: activation and recovery links were relayed from local Mailpit and completed through real public HTTPS Chrome runs. The user confirmed second-device account access, but activation/recovery links were not opened on that device. |
| SC-007 | Partially proved: 10/10 independent frozen-clock stops denied the former public origin at 60 seconds and kept the local listener permitted; one live gateway 61-second expiry passed. Protected local action during each simulated stop remains unmeasured. |

The existing auth performance script only prints its release profile and does not time requests. A numeric before/after p95 comparison against the plan's 10% limit is unavailable.
T022 and T041 remain open for that measurement. T042 remains open for second-device activation and recovery links; the user's second-device sign-in, dashboard, profile edit, and sign-out were successful.

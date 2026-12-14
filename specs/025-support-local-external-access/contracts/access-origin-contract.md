# Access Origin Contract

**Status**: Planned contract for feature 025\
**Spec**: [../spec.md](../spec.md)

## Browser and Gateway

| Journey | Browser origin | Gateway ingress | Application paths |
| --- | --- | --- | --- |
| Built app, local | `http://localhost:8001` | Loopback local listener | `/` and SPA routes, `/api/*`, `/sanctum/csrf-cookie` |
| Built app, external | Operator-set `https://<current-tunnel-host>` | ngrok to loopback tunnel listener | Same paths and same built assets |
| Development only | `http://localhost:5173` | Vite development server | `/api/*` and `/sanctum/csrf-cookie` proxied to backend |

All browser API and CSRF requests use relative paths. The external browser uses one public origin; it never requests `localhost:8001`, `localhost:5173`, or a second tunnel. The ngrok invocation omits `--host-header` so the original visitor `Host` reaches the gateway. The gateway does not trust incoming `X-Forwarded-Host`, `X-Forwarded-Proto`, or `X-Forwarded-For` to classify access. Local and tunnel listeners supply their own trusted HTTP/HTTPS context to PHP.

## Operator Contract

The implementation provides local-only commands, with names and behavior defined here:

| Command | Input | Result |
| --- | --- | --- |
| `php artisan access:tunnel:set <https-origin>` | Bare public HTTPS origin | Atomically replaces active public origin; reports normalized origin; leaves local access running |
| `php artisan access:tunnel:renew <https-origin>` | Exact currently active origin | Extends its trust lease to 60 seconds after renewal; rejects an old or different origin |
| `php artisan access:tunnel:clear` | None | Removes active public origin; local access keeps running |

`set` rejects credentials, wildcard, path, query, fragment, IP/private host, and nonstandard port. It never accepts a URL supplied by an HTTP client. The active origin and `expires_at` live in an ignored runtime file shared by HTTP and mail workers. An operator-run launcher starts ngrok, shows the assigned address for operator confirmation, checks the ngrok local agent API for one live HTTPS endpoint forwarding to the tunnel listener, sets that exact address, and renews it at least every 20 seconds while the endpoint remains live. If the agent stops or the status check fails, renewal stops; the origin loses trusted status within 60 seconds of the last renewal. `clear` revokes immediately. Clearing or changing requires no frontend rebuild or app restart. No public HTTP endpoint can set or renew trust.

## HTTP Access Rules

The rules apply before existing auth and mutation behavior. Existing endpoint paths and JSON response shapes stay unchanged.

| Request condition | Expected behavior |
| --- | --- |
| Local listener with exact allowed local HTTP Host | Continue to existing route and auth rules |
| Tunnel listener with exact active public HTTPS Host | Continue to existing route and auth rules |
| No unexpired tunnel origin, old tunnel Host, unknown Host, or wrong Host/scheme/listener pair | Reject before session-aware route processing; no protected data or mutation |
| Nonempty `Origin` or `Referer` contradicts validated browser origin on credentialed API request | Reject; no mutation |
| Client-supplied forwarded host/protocol/IP headers | Ignore for access mode, links, redirects, cookies, and authorization |
| Anonymous protected request | Existing `401` JSON contract |
| Authenticated state-changing request with no valid CSRF context | Existing `419` contract; no mutation |
| Authenticated request from disallowed origin | `403` or equivalent explicit rejection; no mutation |

Unknown Host rejection uses `400` or a gateway-level equivalent and does not redirect to the attacker-supplied host. Same-origin Fetch Metadata may form part of valid CSRF context under the existing framework; tests must exercise a truly invalid context, not only omit a token in a simulated unit request. CORS remains restricted to explicit local development origins where needed; no public wildcard credential rule is added.

## Cookie and Link Rules

| Property | Local HTTP | Public HTTPS |
| --- | --- | --- |
| Session cookie domain | Host-only local host | Host-only current public host |
| Session/XSRF `Secure` attribute | Compatible with local HTTP | Set for public HTTPS |
| CSRF and authenticated requests | Existing rules | Same rules on public origin |
| Activation/recovery link | Exact validated local origin that requested it | Active public origin when queued mail renders |

The session and XSRF cookies never use a wildcard tunnel domain. A new tunnel hostname may require a new sign-in. Queued external mail cannot fall back to a local or stale address if the active origin disappears or expires. The operator relays test activation/recovery links from local Mailpit; a link already delivered for an old tunnel need not open automatically, and the tester uses the existing resend/recovery flow at the new address. Existing token expiry and one-use behavior remains unchanged.

## Existing Auth Routes in Scope

| Journey | Existing path(s) | Contract check |
| --- | --- | --- |
| Register and activate | `POST /api/v1/auth/register`, `POST /api/v1/auth/activation/confirm`, `POST /api/v1/auth/activation/resend` | Correct origin, CSRF, activation link host |
| Sign in and session | `POST /api/v1/auth/login`, `GET /api/v1/auth/session`, `POST /api/v1/auth/session/continue`, `DELETE /api/v1/auth/session` | Session/cookie scope, authorization, expiry |
| Recover password | `POST /api/v1/auth/password/recovery`, `POST /api/v1/auth/password/reset` | Correct origin, CSRF, recovery link host |
| Protected change sample | Existing authenticated mutation (for example profile update) | Same-origin request, no duplicate or unauthorized mutation |

No new public API endpoint or response field is planned. The backend contract and its tests must pass before frontend transport and UI changes begin.

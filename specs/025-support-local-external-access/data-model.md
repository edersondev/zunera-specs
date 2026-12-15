# Data Model: Local and External Access

**Spec**: [spec.md](spec.md)\
**Research**: [research.md](research.md)

No new database table or user record is required. This feature adds one operator-controlled runtime value and carries validated access context through existing requests and queued mail. Existing user, session, activation-token, and password-reset-token storage remains authoritative.

## Access Origin Configuration

One ignored runtime file under `../zunera-backend/storage/app/private/` holds the current external origin and its renewable trust lease. Only operator commands write or clear it, using atomic replacement. The app reads it afresh for HTTP access checks and queued mail delivery.

| Field | Meaning | Rule |
| --- | --- | --- |
| `origin` | Current public address, such as `https://example.ngrok-free.app` | Bare HTTPS origin; DNS host only; no userinfo, wildcard, path, query, fragment, or nonstandard port |
| `updated_at` | Last set or successful renewal time | Audit/diagnostic metadata; not used to grant access |
| `expires_at` | Trust lease deadline | At most 60 seconds after the last successful renewal; an expired value grants no external access |

An absent, invalid, or expired file means no external origin is active. A local tunnel launcher checks the ngrok agent's live endpoint and renews the exact matching origin before expiry. If the agent stops or its status cannot be checked, renewal stops and trust expires within 60 seconds. The clear command revokes immediately. Local access is independent of this file. The app never learns an allowed origin from an incoming forwarded header.

## Validated Access Context

The access boundary resolves each request before session-aware API handling. This is request-scoped data, not global mutable service state.

| Field | Meaning | Rule |
| --- | --- | --- |
| `mode` | `local` or `external` | Derived from gateway listener context plus exact allowed Host/scheme pair |
| `origin` | Canonical current browser origin | Exact configured local origin or exact active public origin; no trailing slash |
| `host` | Origin host | Must match Host without wildcard or alternate spelling |
| `secure` | Whether browser access is HTTPS | `false` for local listener, `true` for tunnel listener |

Invalid Host, scheme, or nonempty Origin/Referer from another origin yields no context and fails closed. The gateway strips client-supplied forwarded headers and sets listener-specific FastCGI parameters. Local allowed origins include the built-app gateway and the existing Vite development address; both are HTTP loopback addresses. An external request requires the active public HTTPS origin.

## Queued Authentication Link Context

Activation and password-recovery notifications carry a small immutable descriptor in their existing queue payload. Tokens remain in their existing token stores and are never placed in the active-origin file or logs.

| Field | Local request | External request |
| --- | --- | --- |
| `mode` | `local` | `external` |
| `local_origin` | Exact approved local origin used to request mail | `null` |
| Link origin at send | Captured local origin | Current active external origin read at send time |

Registration, activation resend, and recovery capture this descriptor after validation. If the tunnel changes while an external notification waits, it uses the new unexpired active origin. If no active origin exists at delivery, the job must not emit a local or stale link; operator diagnostics identify the failed/deferred mail and the requester can retry after the tunnel is restored. Already-delivered links to an expired tunnel require the existing resend or recovery request flow from the new address.

## Existing State and Relationships

- **User**: Existing owner identity; registration, activation, sign-in, and recovery rules remain unchanged.
- **Session**: Existing server-side session, with host-only browser cookie. Local and public hosts keep separate browser cookie scope; the tunnel host changes with a new URL.
- **Activation token / password-reset token**: Existing expiry and one-use rules remain unchanged. Their notification links use the validated link context above.
- **Gateway listener**: Local HTTP and tunnel HTTP-upstream listeners serve one built frontend and forward existing API/CSRF paths to the same app. The tunnel listener represents public HTTPS after ngrok TLS termination.

## State Transitions

```text
No external origin
  -- operator sets valid current HTTPS origin --> External origin leased
External origin leased
  -- matching live tunnel renews lease -----> External origin leased
External origin leased
  -- operator replaces origin -------------> New external origin leased
External origin leased
  -- renewal stops for 60 seconds ---------> No external origin
External origin leased
  -- operator clears origin ----------------> No external origin
```

Local HTTP access remains available in every state. Unknown hosts and old tunnel origins cannot become credentialed origins after replacement, clearing, or lease expiry. No operation alters user data merely by changing the tunnel address.

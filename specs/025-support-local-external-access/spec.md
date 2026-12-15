# Feature Specification: Support Local and External Zunera Access

**Feature Branch**: `025-support-local-external-access`\
**Backend Branch**: `025-support-local-external-access` (`../zunera-backend`)\
**Frontend Branch**: `025-support-local-external-access` (`../zunera-frontend`)\
**Created**: 2026-12-13\
**Status**: Ready for planning\
**Input**: Approved plan: support local and temporary ngrok access with one frontend build, working authentication and CSRF protection, independent local access when the tunnel stops, and protection against spoofed forwarded headers.

## Clarifications

### Session 2026-12-13

- Q: How many public addresses should the remote browser use? → A: One public HTTPS address serves both the app and protected requests.
- Q: When ngrok gives a new address, how should it become trusted? → A: The operator sets the current tunnel address when starting the tunnel.
- Q: Must local access keep working over HTTP while external access uses HTTPS? → A: Yes; local HTTP and external HTTPS must both work.
- Q: Which existing account journeys must work through the public address? → A: Sign-in, account activation, and password recovery.
- Q: May someone create a new account through the public address? → A: Existing registration works through the public address.

### Session 2026-12-14

- Q: How should remote testers get activation and recovery links? → A: The operator relays test links from local Mailpit; remote inbox delivery is not required.
- Q: What happens to activation or recovery links sent before the tunnel address changes? → A: The tester requests a fresh link at the new address; old-address links need not open automatically.
- Q: If ngrok stops unexpectedly, how should its address lose trusted status? → A: Trust expires automatically without renewal, and the operator can clear it immediately.
- Q: After tunnel renewal stops, how soon must public-origin trust expire? → A: Within 60 seconds.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Use Zunera locally (Priority: P1)

As a developer or authorized tester, I can open Zunera at its configured local address, sign in, use protected features, and sign out without starting an external tunnel.

**Why this priority**: Local development and testing must remain available regardless of the external access service.

**Independent Test**: With the tunnel stopped, open the local app, sign in, read a protected page, save a permitted change, and sign out.

**Acceptance Scenarios**:

1. **Given** the app is running locally and no tunnel is running, **When** I open its local HTTP address, **Then** the app loads and its sign-in flow works.
2. **Given** I am signed in locally, **When** I open a protected page and save an authorized change, **Then** both succeed and I remain on the local address throughout the journey.
3. **Given** I am signed in locally, **When** the external tunnel starts or stops, **Then** my local session and authorized actions continue without a rebuild or configuration change.
4. **Given** I sign out or my local session expires, **When** I try a protected action, **Then** the action is denied until I sign in again.

---

### User Story 2 - Use the same app through a temporary external address (Priority: P1)

As an authorized remote tester, I can open the temporary HTTPS address, sign in, use protected features, and sign out while the local app remains available.

**Why this priority**: Remote testing must work without rebuilding the frontend or replacing the local address with each new tunnel address.

**Independent Test**: Build the frontend once, start a tunnel, and complete sign-in, protected read, protected change, and sign-out from another device through the external address. Verify the local journey still works using that same build.

**Acceptance Scenarios**:

1. **Given** the app is running and a tunnel exposes it at a temporary HTTPS address, **When** I visit that address, **Then** the same built app and its protected requests use that one address without browser mixed-content or cross-origin failures.
2. **Given** I visit the external address without a session, **When** I sign in, **Then** I can read a protected page and save an authorized change using that address.
3. **Given** I sign out or my external session expires, **When** I try a protected action, **Then** the action is denied until I sign in again.
4. **Given** the tunnel address changes, **When** the operator sets the new address and I open it, **Then** the same build works without embedding the previous address; I can sign in under the new address.
5. **Given** the tunnel stops, **When** I use the local address, **Then** the local journey still works. The former external address no longer provides access through that stopped tunnel.
6. **Given** I register through the external address, **When** the operator relays my activation link from local Mailpit and I follow it, **Then** I can activate the account on the active external address.
7. **Given** I request password recovery through the external address, **When** the operator relays my recovery link from local Mailpit and I follow it, **Then** I can complete recovery on the active external address.
8. **Given** an activation or recovery link was sent for an earlier tunnel address, **When** that address stops working, **Then** I can visit the new active address, request a fresh link, and complete the journey after the operator relays it.

---

### User Story 3 - Reject forged request origin details (Priority: P2)

As an app owner, I need untrusted request headers and origins to leave authentication, redirects, and protected changes secure during local and tunnel access.

**Why this priority**: A public tunnel increases exposure to malicious requests, including false claims about the original host and connection security.

**Independent Test**: Send requests with forged forwarded host, protocol, and origin information through untrusted entry points; verify they do not gain access, bypass change protection, or create attacker-controlled redirects or links.

**Acceptance Scenarios**:

1. **Given** a request arrives from an untrusted source with forged forwarded host or protocol details, **When** the app handles it, **Then** those details do not alter the trusted public origin, redirect destination, or security properties of the session.
2. **Given** a protected change lacks valid session and CSRF context for the address used, **When** it is submitted locally or externally, **Then** it is rejected without changing data.
3. **Given** an arbitrary third-party origin makes a credentialed request, **When** the app evaluates it, **Then** it is not treated as an authorized app origin.
4. **Given** the app produces an authentication redirect or user-facing link during a valid local or external visit, **When** the browser follows it, **Then** it remains on the appropriate trusted address and uses the appropriate connection security.

### Edge Cases

- The external tunnel is unavailable at startup, stops during an authenticated visit, or restarts with a different address.
- The tunnel process stops without an orderly clear command; external-origin trust expires without affecting local HTTP access.
- A user is signed in on both addresses; the sessions remain scoped to their respective addresses rather than relying on shared browser cookies.
- A session expires between page load and a protected change; the user receives a clear sign-in path and the change is not applied.
- A request claims an HTTPS scheme or a different host using forwarded headers but reaches an untrusted entry point.
- A legitimate HTTPS tunnel request reaches the local app after TLS termination; authentication and CSRF still work without downgrading the browser visit.
- A stale external address appears in a cached page, redirect, or configured link after the tunnel address changes.
- An activation or recovery link delivered before a tunnel rotation may still contain the old address; the tester requests a fresh link through the new active address.
- A remote visitor opens the app on a narrow screen or a browser with strict cookie and mixed-content checks.

### Acceptance Verification

- **Automated**: Exercise local and simulated trusted-proxy journeys for registration, activation, sign-in, protected read and change, sign-out, password recovery, session expiry, CSRF rejection, origin restriction, redirect/link origin, and forged forwarded headers. Verify that the same build works for both configured addresses.
- **Manual**: With one completed frontend build, use a real temporary ngrok HTTPS address from a second device to complete registration, activation, sign-in, protected change, password recovery, and sign-out. The operator relays activation and recovery links from local Mailpit without exposing its UI. Repeat the local journey before, during, and after the tunnel runs. Confirm browser security panels show no mixed-content, blocked-cookie, or cross-origin failures. Repeat after the tunnel address changes.
- **Deployment check**: Confirm setup instructions describe the local address, how to start and stop the temporary tunnel, required environment values, and the boundary between temporary remote testing and production deployment.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The configured local address MUST support the existing sign-in, authenticated read and change, session-expiry, and sign-out journeys while no external tunnel is running.
- **FR-002**: One temporary public HTTPS address MUST serve the app, its protected requests, and existing registration, account activation, sign-in, and password recovery journeys while local access remains available.
- **FR-003**: One completed frontend build MUST work from both addresses, including after the tunnel address changes, without rebuilding or editing an address embedded in the build.
- **FR-004**: Browser requests, newly generated account activation and recovery links, and user-facing navigation during either journey MUST use the correct address and connection security for that visit. The external journey MUST not produce mixed-content requests or navigation to a fixed local or stale tunnel address. Links already delivered before tunnel rotation MAY contain the old address and are handled by FR-012.
- **FR-005**: Session cookies and CSRF protection MUST function for permitted changes over local HTTP and external HTTPS at the same time. External session cookies MUST be restricted to HTTPS; local HTTP access MUST remain usable with cookies scoped to the local address. A missing, expired, or invalid session or CSRF context MUST reject the change without applying it.
- **FR-006**: A session established through one address MUST not depend on cookies scoped to the other address. Changing the tunnel address MAY require a new sign-in at the new address.
- **FR-007**: The app MUST accept external-origin details only from the configured trusted tunnel path. Forged forwarded host or protocol details from untrusted sources MUST not influence redirects, links, session security, or authorization.
- **FR-008**: Credentialed access from arbitrary third-party origins MUST be rejected. The operator MUST set the current tunnel address when starting or changing the tunnel; only that address and permitted local origins MAY receive credentialed access, without a blanket wildcard trust rule.
- **FR-009**: Stopping or changing the tunnel MUST NOT disable, redirect, or require reconfiguration of local access.
- **FR-010**: Setup guidance MUST make the temporary tunnel procedure repeatable, including setting and replacing the current tunnel address without a frontend rebuild, and identify the configuration needed for authentication, CSRF, and trusted origin handling.
- **FR-011**: Temporary remote testing MUST support activation and password recovery when an operator relays the test links from local Mailpit. The Mailpit interface MUST remain local; direct delivery to a remote tester's inbox is not required for this feature.
- **FR-012**: When a delivered activation or recovery link points to an inactive tunnel address, the tester MUST be able to request a fresh link from the new active address and complete the existing flow after operator relay. The old link need not open or redirect automatically.
- **FR-013**: The operator-set public origin MUST have a renewable trust lease. If renewal stops, external-origin trust MUST expire within 60 seconds; the operator clear action MUST revoke it immediately. Neither path may interrupt local HTTP access.

### Security and Quality Requirements *(mandatory)*

- **SQR-001**: Existing authentication and authorization requirements MUST apply equally to local and external access. An external address MUST not expose protected data or actions to anonymous visitors.
- **SQR-002**: Changed entry points and origin handling MUST validate allowed hosts, origins, and trusted proxy information before accepting credentialed or state-changing requests. Failed validation MUST not mutate data.
- **SQR-003**: Automated coverage MUST include both address journeys, security behavior at the access boundary, and the existing registration, activation, sign-in, recovery, and protected-change contracts. A real-tunnel manual check MUST cover the public HTTPS browser path that simulated tests cannot prove.
- **SQR-004**: No new app secrets, user uploads, or production deployment are part of this feature. Tunnel credentials and temporary addresses MUST not be committed to the repository or exposed in the frontend build. Existing private-data protections remain in force.
- **SQR-005**: Error and session-expiry states MUST give an authorized user a clear path to retry or sign in again on the address currently in use.

### Delivery Scope *(mandatory)*

1. **Backend** (`../zunera-backend`): Define the access and authentication contract for permitted local and external origins; validate host, origin, and trusted proxy information; preserve authorization and CSRF behavior; document configuration; and test the contract and security cases before frontend delivery.
2. **Frontend** (`../zunera-frontend`): Use the settled backend contract for authentication and protected requests from either address with one build; keep navigation on the current address; provide clear session and request errors; document the operator journey; and cover local and external user flows.

### Key Entities *(include if feature involves data)*

- **Access address**: A configured local address or temporary public HTTPS address from which an authorized user visits the same app.
- **Session**: The authenticated browser state associated with an access address; it is subject to existing authorization and expiry rules.
- **Trusted access path**: The configured route by which the tunnel forwards a public visit to the local app, including the trustworthy origin details for that visit.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 10 consecutive local HTTP runs with the tunnel stopped, sign-in, one protected read, one protected change, and sign-out all complete successfully; an unauthorized change fails in every run.
- **SC-002**: In 10 consecutive external runs through a live temporary HTTPS address, the same four authorized steps succeed with the same frontend build used locally; browser inspection reports zero mixed-content, blocked-cookie, or cross-origin failures, and external session cookies are restricted to HTTPS during those runs.
- **SC-003**: In three start/stop cycles and one tunnel-address change, local access remains usable throughout, and the changed external address supports the same build after a new sign-in within 2 minutes of the operator setting that address.
- **SC-004**: In every automated security case, missing or invalid sessions and unapproved origins expose zero protected records; missing or invalid CSRF context causes zero changes; forged forwarded host or protocol information causes zero attacker-controlled redirects or links.
- **SC-005**: Setup guidance lets a developer with the existing local stack complete local access, start the temporary tunnel, verify external sign-in, and return to local-only access in 15 minutes or less, excluding initial dependency installation.
- **SC-006**: In one external registration and activation run and one external password-recovery run, operator-relayed links from local Mailpit open on the active public HTTPS address and the user completes each journey without switching to the local address.
- **SC-007**: In 10 simulated unexpected tunnel stops, the former public origin is denied within 60 seconds of the last renewal in every case, while local HTTP sign-in and protected actions remain available throughout.

## Assumptions

- This feature supports local development and authorized temporary remote testing. Production hosting, new authentication methods, changes to the existing registration rules, and new public sharing permissions are outside scope; existing registration remains available through the public address.
- The existing sign-in, session, CSRF, and authorization rules remain authoritative for both addresses.
- The local app is already running before the tunnel starts. The tunnel is an optional operator-controlled service, not a prerequisite for local access.
- The operator-controlled tunnel process renews its active-origin lease while running; a stopped process does not leave the public origin trusted indefinitely.
- The ngrok invocation preserves the visitor's original `Host` by omitting `--host-header`. This is the agreed tunnel assumption for planning and acceptance tests.
- The browser uses HTTPS at the temporary public address. TLS may terminate before the request reaches the local app, so trusted origin details must be distinguished from user-supplied headers.
- A changed temporary tunnel address is a new browser origin and may require the tester to sign in again. Existing user data is shared by the same running app; browser sessions need not be shared between origins.
- An activation or recovery link already delivered before tunnel rotation may be unusable at its old address; the tester uses the existing resend or recovery flow from the new active address.
- Temporary remote tests use existing local Mailpit mail capture. The operator relays activation and recovery links to the remote tester; the Mailpit interface and direct inbox delivery are outside the public access path.

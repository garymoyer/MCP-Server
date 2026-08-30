# Feature Specification: MCP Gateway on Azure Functions

**Feature Branch**: `001-mcp-gateway-azure-functions`

**Created**: 2026-08-30

**Status**: Draft

**Input**: User description: "Build an MCP server running on Azure Functions that aggregates and
exposes APIs from internal backend platforms as MCP tools, so a super agent platform can
integrate once with the MCP server instead of onboarding individually to every backend API."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Single integration point for the agent platform (Priority: P1)

As an operator of the super agent platform, I connect to one MCP endpoint and discover a
curated set of tools. I never integrate directly with any individual backend platform's API,
auth flow, or schema.

**Why this priority**: This is the entire value proposition of the gateway — without it, the
agent platform is back to onboarding N backends individually. Nothing else matters if this
doesn't work.

**Independent Test**: Point an MCP client at the deployed endpoint, call tool discovery, and
confirm tools from at least one backend platform are listed with valid schemas — deliverable
and demoable with a single backend wired up.

**Acceptance Scenarios**:

1. **Given** the MCP server is deployed and at least one backend adapter is registered,
   **When** an authenticated MCP client requests the tool catalog, **Then** it receives the
   full set of currently exposed tools with accurate input/output schemas.
2. **Given** a valid tool call from an authenticated MCP client, **When** the server routes it
   to the corresponding backend adapter, **Then** the client receives a normalized result
   without any backend-specific error codes, headers, or shapes leaking through.

---

### User Story 2 - Add a new backend platform without touching the gateway core (Priority: P2)

As the engineering team, I add a new backend platform integration by writing one adapter
module and registering its tools, without modifying the MCP transport, auth, or logging
layers.

**Why this priority**: This is what makes the gateway scale to "every backend API" instead of
becoming a second integration bottleneck. It's the mechanism that delivers the promise of P1
over time.

**Independent Test**: Add a second backend adapter following the established adapter contract
and confirm its tools appear in the catalog and route correctly, with zero changes to
existing adapters, auth, or transport code.

**Acceptance Scenarios**:

1. **Given** an existing gateway with one backend adapter live, **When** a second adapter is
   added and registered, **Then** both backends' tools are available side by side and neither
   affects the other's behavior.
2. **Given** a new adapter is added, **When** it is reviewed, **Then** it requires no changes
   outside its own module and its own tool registrations.

---

### User Story 3 - Trace an agent action end-to-end (Priority: P2)

As an engineer operating the gateway, I can take a single MCP tool call and trace it through
to every downstream backend call it triggered, including latency and outcome of each, using a
shared correlation ID.

**Why this priority**: Without this, a failing or slow agent action is undiagnosable — the
gateway becomes a black box exactly where visibility matters most (it fans out to systems we
don't otherwise observe together).

**Independent Test**: Trigger a tool call that fans out to a backend, then locate the full
trace in Application Insights by the MCP request's correlation ID, showing the downstream
call(s), their latency, and outcome.

**Acceptance Scenarios**:

1. **Given** an MCP tool call that triggers one or more backend calls, **When** the call
   completes (success or failure), **Then** a single correlation ID ties the MCP request to
   every backend call it made, visible in one trace.
2. **Given** a backend call fails, **When** the failure is logged, **Then** it is attributed
   to the correct backend and surfaced to the MCP client via the normalized error contract
   (not swallowed or misattributed).

---

### User Story 4 - Isolate a misbehaving backend (Priority: P3)

As an operator, when one backend platform is slow or down, only the tools depending on it
degrade — the rest of the gateway keeps serving other backends normally.

**Why this priority**: Protects the blast radius of the gateway becoming a single point of
failure for every backend it fronts. Important, but the gateway delivers value before this
resilience layer is fully built out.

**Independent Test**: Simulate one backend adapter timing out or erroring continuously, and
confirm tool calls to other backends continue to succeed with normal latency.

**Acceptance Scenarios**:

1. **Given** one backend is failing continuously, **When** its circuit breaker trips, **Then**
   calls to its tools fail fast with a clear error instead of hanging, while other backends'
   tools are unaffected.

---

### Edge Cases

- What happens when a backend platform's API contract changes (breaking schema change) without
  warning? The adapter's normalized contract should fail closed (surface a clear error) rather
  than pass through corrupted data.
- How does the system handle an MCP client requesting a tool that exists in the catalog but
  whose backend is currently unreachable?
- How does the system handle partial failure when a single MCP tool call fans out to multiple
  backend calls and only some succeed?
- What happens when two backend platforms expose semantically similar operations (e.g., both
  have a "get customer" concept) — how are tool names disambiguated in the catalog?
- How is a backend credential rotation (new secret in Key Vault) picked up without requiring a
  redeploy or restart?
- What happens when the MCP client's own auth token expires mid-session?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST expose an MCP-compliant server (tool discovery and tool
  invocation) reachable by a single endpoint.
- **FR-002**: The system MUST authenticate and authorize the calling agent platform before any
  tool discovery or invocation is served.
- **FR-003**: The system MUST route each tool invocation to the correct backend-platform
  adapter based on the tool being called.
- **FR-004**: Each backend platform integration MUST be implemented as an isolated adapter
  module that owns that backend's auth, request/response shape, and error handling.
- **FR-005**: The system MUST translate each backend adapter's native errors into a consistent,
  normalized error contract returned to the MCP client (e.g., distinguishing auth failure,
  timeout, validation error, and backend-side failure).
- **FR-006**: The system MUST NOT expose any backend platform's raw API surface directly —
  every exposed tool is a deliberate, reviewed capability with its own input/output schema.
- **FR-007**: The system MUST store all backend credentials in a managed secret store and
  retrieve them via managed identity; no backend credential is ever visible to or held by the
  calling agent platform.
- **FR-008**: The system MUST log every MCP tool invocation and every downstream backend call
  it triggers under a shared correlation ID, in a queryable, structured form.
- **FR-009**: The system MUST apply rate limiting, timeout, and failure-isolation (e.g.,
  circuit breaking) on a per-backend basis, so one backend's failure does not degrade calls to
  other backends.
- **FR-010**: The system MUST support adding a new backend platform's tools without modifying
  the MCP transport, authentication, or logging layers.
- **FR-011**: The system MUST version its exposed tool catalog so tools can be added or
  deprecated without breaking MCP clients mid-session.
- **FR-012**: System MUST authenticate the calling agent platform via
  [NEEDS CLARIFICATION: MCP client auth model not specified — API key, OAuth2/Entra ID app
  registration, mTLS, or something else?]
- **FR-013**: The initial backend platforms to wrap are
  [NEEDS CLARIFICATION: no backend platforms named yet — need at least the first 1-2 systems
  and their operations to scope an MVP adapter set].
- **FR-014**: The runtime/language for the Azure Functions app is
  [NEEDS CLARIFICATION: not specified — affects available MCP tooling maturity and team
  ramp-up; candidates include .NET isolated worker, Node.js, Python].
- **FR-015**: The MCP transport (and therefore hosting-plan choice) is
  [NEEDS CLARIFICATION: stdio is not viable for a hosted gateway — likely Streamable HTTP, but
  confirm against what the super agent platform's MCP client actually supports].

### Key Entities *(include if feature involves data)*

- **MCP Tool**: A single callable capability exposed to the agent platform. Has a name,
  description, versioned input schema, versioned output schema, and is backed by exactly one
  backend adapter operation.
- **Backend Adapter**: The isolation boundary for one backend platform. Owns that backend's
  auth, request/response translation, error normalization, and resilience policy (timeout,
  rate limit, circuit breaker).
- **Tool Invocation / Trace**: A single MCP tool call from a client, correlated across every
  backend call it triggered, with timing and outcome recorded per hop.
- **Agent Platform Client**: The single consumer of the MCP server — authenticated once,
  authorized against a specific slice of the tool catalog.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The agent platform integrates against exactly one endpoint and can discover and
  successfully invoke tools spanning every wired-up backend platform, with zero backend-specific
  integration code on the agent platform's side.
- **SC-002**: Adding a new backend platform to the gateway requires only a new adapter module
  and tool registration — no changes to existing adapters, transport, or auth code — verified by
  a code-review checklist and, ideally, a test that fails if unrelated files change.
- **SC-003**: 100% of tool invocations produce a single, queryable trace (by correlation ID)
  spanning the MCP request and every backend call it triggered, in Application Insights.
- **SC-004**: A backend platform experiencing sustained failures degrades only its own tools;
  tool calls to unaffected backends continue to succeed within normal latency bounds during the
  same window.
- **SC-005**: No backend credential is ever observable outside its owning adapter — verified by
  a security review of logs, error payloads, and the MCP client-facing contract.

## Assumptions

- The "super agent platform" speaks MCP natively (tool discovery + invocation) and can connect
  over whatever transport the gateway settles on (to be confirmed — see FR-015).
- Backend platforms are internal systems the engineering team already has credentials/API
  access to provision; this spec does not cover requesting access to new external SaaS APIs.
- v1 targets a small number of backend platforms (to be named per FR-013) rather than an
  open-ended catalog; the adapter pattern is what makes later growth cheap, not a v1 requirement
  to wrap everything at once.
- Azure Functions Premium plan or Azure Container Apps is assumed over Consumption plan if the
  chosen MCP transport needs persistent/streaming connections, per the project constitution;
  this is to be confirmed once the transport (FR-015) is settled.
- Existing Azure AD/Entra ID tenant and Key Vault are available for managed identity and secret
  storage; no new identity provider needs to be stood up.

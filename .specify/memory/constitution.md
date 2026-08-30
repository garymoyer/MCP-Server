# MCP-Server Constitution

## Core Principles

### I. Adapter Isolation
Every backend platform integration lives behind its own adapter module with a
normalized request/response and error contract. Backend-specific shapes,
auth quirks, and pagination/versioning idiosyncrasies MUST NOT leak past the
adapter boundary into the MCP tool layer. Adding a new backend platform means
adding a new adapter module and registering its tools — it MUST NOT require
changes to the MCP transport, auth, or logging layers.

### II. Secrets Never in Code or Config
All backend credentials and secrets are held in Azure Key Vault and accessed
via Managed Identity at runtime. No secrets, connection strings, or tokens
in application settings, source control, or container images. Each backend
adapter's identity is least-privilege: scoped only to what that backend call
requires.

### III. Infrastructure as Code
All Azure infrastructure (Function App, Key Vault, Application Insights,
networking/private endpoints, hosting plan) is defined in Bicep or Terraform
and deployed via CI/CD. No manual portal changes to any environment that
matters (staging or production).

### IV. Test-First Adapters
Each backend adapter is independently unit-testable against a mocked backend
before it is wired into the MCP tool layer. Every MCP tool has a typed
input/output schema and at least one test exercising its happy path and its
primary failure mode (backend timeout, auth failure, validation error).

### V. End-to-End Observability
Every MCP request is logged with a correlation ID that is threaded through
each downstream backend call it triggers, into Application Insights. A
single agent action MUST be traceable end-to-end: from MCP tool invocation
through every backend call it fanned out to, including latency and outcome
of each.

### VI. One Front Door, Layered Auth
The MCP server authenticates and authorizes the calling agent platform
independently of how it authenticates to each downstream backend. The agent
platform integrates once, against the MCP server's auth model; it never
holds or sees per-backend credentials. Tool exposure is curated and
versioned — the MCP tool catalog is a deliberate, reviewed surface, not a
raw passthrough of whatever the backends expose.

### VII. Resilience per Backend
Rate limiting, timeouts, and circuit breaking are applied per backend
adapter, so a slow or failing backend degrades only the tools that depend on
it and cannot take down the whole MCP server.

## Technology Constraints

- Hosting: Azure Functions. The hosting plan (Consumption vs. Premium vs.
  Azure Container Apps) MUST be chosen deliberately based on the MCP
  transport's connection lifetime — long-lived streaming transports
  (Streamable HTTP/SSE) require a plan that supports persistent connections
  and avoids cold-start penalties mid-session.
- All traffic over TLS. MCP client auth is enforced before any tool is
  invoked; unauthenticated or unauthorized calls never reach an adapter.
- Structured JSON logging throughout, correlation ID propagated from the
  inbound MCP request to every outbound backend call.

## Development Workflow

- Every feature starts as a spec (`/speckit-specify`) before a plan
  (`/speckit-plan`) before tasks (`/speckit-implement`). Ambiguities are
  resolved via `/speckit-clarify` before planning, not guessed at during
  implementation.
- New backend integrations are reviewed for adapter isolation (Principle I)
  and least-privilege credentials (Principle II) before merge.
- CI MUST run adapter unit tests and, where a backend sandbox exists,
  integration tests, before any deploy.

## Governance

This constitution supersedes ad hoc practice. Amendments require a recorded
rationale and a version bump per semantic versioning below. Any exception to
a Core Principle (e.g., a temporary passthrough tool bypassing adapter
isolation) MUST be justified in the relevant plan.md's Complexity Tracking
section, including the removal plan.

**Version**: 1.0.0 | **Ratified**: 2026-08-30 | **Last Amended**: 2026-08-30

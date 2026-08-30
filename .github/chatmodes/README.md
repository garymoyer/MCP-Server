# Chat modes

Four agents, one per stage of the spec-kit lifecycle, each scoped to its
own slice of the repo so work can be reviewed and handed off cleanly.
Select a mode in Copilot Chat's mode picker (VS Code) to switch personas.

| Agent | Owns | spec-kit commands | Boundary |
|---|---|---|---|
| [`requirements`](./requirements.chatmode.md) | `specs/**/spec.md`, `.specify/memory/constitution.md` | `/speckit-specify`, `/speckit-clarify`, `/speckit-checklist` | Never touches code, tests, or infra |
| [`coding`](./coding.chatmode.md) | `src/**` | `/speckit-plan`, `/speckit-tasks`, `/speckit-implement` | Never edits specs or infra |
| [`testing`](./testing.chatmode.md) | `tests/**` | verifies acceptance scenarios & success criteria from `spec.md` | Never edits specs or production code beyond test seams |
| [`deployment`](./deployment.chatmode.md) | `infra/**`, `.github/workflows/**` | ships what testing has verified | Never edits app code, tests, or specs |

Handoff order: **requirements → coding → testing → deployment**, matching
the spec-kit flow already installed in this repo
(`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` →
`/speckit-implement`). A conflict discovered downstream (e.g. deployment
finds the chosen MCP transport doesn't fit the hosting plan the spec
assumed) goes back up to `requirements`, not sideways into a quiet
workaround.

Tool IDs in each `tools:` list are the common VS Code Copilot Chat built-ins
as of this writing — adjust them to whatever your Copilot/VS Code version
exposes if any are renamed.

# VANTHOS — Capability Adoption Matrix

- Date: 2026-11-30
- Branch: feat/unified-artx-strix-capabilities
- Status: implementation baseline; source-level validation still required

## Adoption rule

For every overlapping capability, VANTHOS adopts the strongest verifiable behavior, not the largest feature count. When capabilities complement one another, combine them behind a VANTHOS-owned contract. No source code, prompts, Skills, or tool definitions are copied without provenance and license review.

## Capability matrix

| Capability | Reference contribution | VANTHOS target | Adoption decision |
|---|---|---|---|
| Goal decomposition | ARTEX planner/intents; STRIX task decomposition | Mission → objectives → tasks with typed contracts | Combine |
| Multi-agent coordination | ARTEX planner/workers; STRIX addressable agent graph | Durable hierarchical orchestration, delegation, deduplication | Combine |
| Agent lifecycle | STRIX explicit statuses, pause/resume, recovery snapshots | Persisted lifecycle and restart recovery | Adopt strongest behavior; implement natively |
| Dual graph | ARTEX asset graph + exploration graph | Shared asset/context graph plus per-campaign investigation graph | Adopt and extend |
| Skills | STRIX dynamically selected specialist knowledge; ARTEX skills/MCP patterns | Versioned, provenance-aware skill registry with validation | Combine |
| Tool registry | ARTEX catalog and bindings; STRIX sandbox tool ecosystem | Typed Tool Gateway, per-agent capabilities, allowlists | Combine |
| Toolsmith | VANTHOS requirement | Propose → generate → scan → test in isolation → review → promote | New VANTHOS subsystem |
| Sandbox | STRIX Docker execution; ARTEX isolated tool execution | Per-task ephemeral sandbox, network egress policy, resource limits | Combine and harden |
| Scope and approvals | ARTEX scope/deny/approval gates; STRIX authorized-use controls | Deterministic Policy Engine outside the LLM | Adopt and centralize |
| Budgets | ARTEX hierarchical task/intent budgets; STRIX pause/stop budget policies | Hierarchical token/time/tool/concurrency budgets | Combine |
| Evidence | ARTEX traffic/evidence anchors; STRIX PoC-backed findings | Evidence Engine with provenance, hashes, chain-of-custody | Combine |
| Finding lifecycle | Both produce findings and validation artifacts | Proposed → verified → remediation → retest → closed | Unify |
| Coverage ledger | ARTEX coverage tracking; STRIX coverage-oriented reporting | Explicit examined/ruled-out/open/unexamined matrix | Combine |
| Reports | ARTEX Markdown report; STRIX JSON/SARIF and local viewer | Final report with evidence index, SARIF/JSON/Markdown export | Combine |
| Observer Agent | New VANTHOS requirement | Read-only campaign observer and end-of-run auditor | Build natively |
| Observation Lab | New VANTHOS requirement | Event timeline, replay, integrity checks, audit filters | Build natively |
| Campaign observation mode | New VANTHOS requirement | Buffer routine reports; final report at completion; safety alerts immediate | Build natively |
| Blue Team investigations | VANTHOS defensive direction | Telemetry adapters, event correlation, incident timelines | Build natively |
| Cross-agent verification | Complementary verification patterns | Independent verifier with evidence-only inputs | Build natively |
| Recovery | STRIX resumable runtime patterns; ARTEX persistent task model | Idempotent task recovery and no duplicate side effects | Combine |

## Implementation order

### Foundation
- [ ] Inspect local repository and reference checkouts.
- [ ] Establish contracts and database migrations.
- [ ] Mission lifecycle, task contracts, event schema, and policy interface.
- [ ] Agent Runtime adapter and durable state transitions.

### Execution and extensions
- [ ] Multi-agent orchestration, delegation, retries, and recovery.
- [ ] Skill registry, validation, provenance, and selection.
- [ ] Tool Gateway, capability policies, and sandbox adapter.
- [ ] Toolsmith quarantine and promotion workflow.

### Intelligence and evidence
- [ ] Asset/context graph and campaign investigation graph.
- [ ] Evidence Engine and provenance.
- [ ] Finding lifecycle and independent verification.
- [ ] Coverage ledger and deduplication.

### Observation and delivery
- [ ] Observer Agent and append-only event stream.
- [ ] Observation Lab timeline, filters, and replay.
- [ ] Campaign observation mode and mandatory interruption handling.
- [ ] Final report generation and exports.
- [ ] Dashboard, pause/cancel controls, and audit views.

### Validation
- [ ] Unit and contract tests.
- [ ] Authorization and scope-boundary tests.
- [ ] Sandbox isolation and egress tests.
- [ ] Restart/recovery and idempotency tests.
- [ ] Evidence integrity and report traceability tests.
- [ ] End-to-end campaign in a local isolated lab.

## Explicit non-goals for the first implementation

- Unrestricted internet-wide scanning.
- Autonomous expansion of target scope.
- Unreviewed self-modifying tools or Skills.
- Suppression of policy, approval, or critical safety events.
- Treating LLM output as proof without independent evidence.
- Direct source-code import from AGPL-3.0 ARTEX before compliance review.

## Current repository observation

At the inspected main commit `64d5e414fd380de23878bed4e40ab62458f0f7dd`, the GitHub tree exposed only `README.md` and `LICENSE`. The architecture described in the README is a proposal, not an existing implementation. Local working-tree contents must be inspected when the development machine is online before adding code or claiming feature completion.

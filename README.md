# VANTHOS

> **Beyond detection. Beyond pentesting. Security intelligence that proves.**

**VANTHOS** is an early-stage open-source project for a unified security intelligence platform. Its intended direction is to coordinate authorized Red Team assessments and Blue Team investigations through governed AI agents, controlled tools, traceable evidence, and independent verification.

> [!WARNING]
> **Architecture and research stage.** This README describes the proposed design and research-derived decisions. It does not claim that the agents, integrations, tools, or platform described below are already implemented or production-ready.

**Project principles:** Autonomy with accountability · Evidence before claims · Human-governed execution · Authorized security work only.

---

## 1. Project vision

Security work is often fragmented across penetration-testing tools, agent frameworks, telemetry platforms, incident workflows, and reporting systems. VANTHOS aims to connect these activities through a shared mission model and a common evidence and verification layer.

The project studies two independent open-source references:

- **[ARTEX](https://github.com/BaaRai/ARTEX)** — a self-hosted, Go-based, multi-agent penetration-testing system. Its documented design includes goal decomposition, planner/worker execution, asset and exploration graphs, a configurable tool catalog, traffic recording, approvals, budgets, skills, and MCP integrations.
- **[STRIX AI](https://github.com/usestrix/strix)** — an AI penetration-testing platform with specialized testing workflows, agent collaboration, Docker-based execution, vulnerability validation with proof-of-concept evidence, reporting, and CI/CD-oriented workflows and skills.

VANTHOS is **not a fork, wrapper, or code merger** of either project. It is a separate architecture that studies their public design patterns and proposes a governed Red + Blue security workflow with its own contracts, policies, data model, and verification lifecycle.

## 2. What VANTHOS learns from each project

### ARTEX — orchestration, exploration, and operational control

The ARTEX reference is especially relevant to how VANTHOS may coordinate autonomous work:

- Goal decomposition and planning before execution.
- A planner that dispatches bounded work to workers.
- Separation between shared asset knowledge and per-mission exploration progress.
- Links between tasks, assets, facts, and findings.
- A tool catalog with agent-level bindings and schemas.
- Traffic recording and evidence associated with observed activity.
- Human approval gates, scope controls, execution budgets, and task lifecycle controls.
- Skills and MCP as extension mechanisms.

**VANTHOS adaptation:** a mission orchestrator, asset/context graph, investigation graph, role-based tool registry, auditable execution events, and policy-controlled task dispatch.

### STRIX AI — security-testing workflows and validated findings

The STRIX reference is especially relevant to the Red Team workflow and developer-facing security lifecycle:

- Specialized workflows for application, web, API, code, and OWASP-oriented assessments.
- Agent-driven reconnaissance, testing, and validation.
- A sandboxed execution model.
- Findings supported by proof-of-concept artifacts and remediation guidance.
- Structured reports, including SARIF-oriented output.
- Skills for pentest execution, vulnerability remediation, and CI security scanning.
- Local CLI and managed execution modes.

**VANTHOS adaptation:** reusable assessment skills, typed tool adapters, evidence-backed findings, remediation/retest lifecycle, and CI integration as a later extension.

### Comparative design matrix

| Design concern | ARTEX reference | STRIX reference | VANTHOS direction |
|---|---|---|---|
| Agent coordination | Goals, planner, workers, orchestration agents | Collaborative pentest agents | Mission Engine + role-based Agent Runtime |
| Work decomposition | Goal/intent model | Assessment workflows and agent tasks | Typed mission → objectives → bounded tasks |
| Environment context | Asset graph and exploration graph | Target/repository context | Shared asset inventory + per-mission investigation graph |
| Tools | Catalog, agent bindings, MCP, skills | Pentest toolkit and sandbox tools | Allowlisted Tool Gateway with typed schemas |
| Red Team | Autonomous pentest execution | Core product capability | Authorized, scoped assessment workflow |
| Blue Team | Useful orchestration and evidence patterns to adapt | Not the primary product focus | Dedicated telemetry investigation and correlation |
| Evidence | Traffic capture and finding context | Validated PoCs and structured findings | Provenance-aware Evidence Engine + independent verifier |
| Governance | Scope, approvals, budgets, execution controls | CLI budgets, sandbox and authorization guidance | Deterministic Policy Engine across every tool call |
| Remediation | Findings and retesting patterns | Fix guidance and retest workflows | Tracked remediation and assurance lifecycle |
| Delivery | Self-hosted operational UI | CLI, reports, CI/CD and managed workflows | Local-first MVP, API/dashboard, integrations later |

The table describes research observations and design choices, not a claim that the reference projects have identical capabilities or implementation details.

## 3. Product architecture

### 3.1 High-level system

VANTHOS is proposed as a modular system. The initial implementation should favor a **modular monolith for core application services plus a separately isolated agent execution runtime**. This avoids premature microservice complexity while preserving security boundaries.

```mermaid
flowchart TB
    OP[Security Operator]
    UI[Operations Dashboard]
    API[API Gateway]
    ME[Mission Engine]
    PE[Deterministic Policy Engine]
    AR[Agent Runtime]
    TG[Tool Gateway]
    RED[Red Team Agents]
    BLUE[Blue Team Agents]
    COR[Correlation Agent]
    VE[Independent Verification]
    EE[Evidence Engine]
    DB[(PostgreSQL)]
    OBS[OpenTelemetry]
    EXT[Approved Tool and Telemetry Adapters]

    OP --> UI --> API --> ME
    ME --> PE
    PE --> AR
    AR --> RED
    AR --> BLUE
    AR --> COR
    RED --> TG
    BLUE --> TG
    COR --> EE
    TG --> EXT
    EXT --> EE
    EE --> VE
    VE --> DB
    ME --> DB
    PE --> DB
    AR --> OBS
    TG --> OBS
```

**Critical boundary:** agents propose work; the Mission Engine and Policy Engine decide whether it is permitted. An LLM must never grant itself permissions, expand a target scope, or bypass an approval requirement.

### 3.2 Core components

| Component | Proposed technology | Responsibility |
|---|---|---|
| Operations Dashboard | Next.js + TypeScript | Missions, assets, approvals, findings, evidence, and reports |
| API Gateway | Go | Authentication, authorization, request validation, and API contracts |
| Mission Engine | Go | Mission state, scheduling, task dispatch, cancellation, and lifecycle |
| Policy Engine | Go / deterministic rules | Scope, tool permissions, budgets, risk gates, and approvals |
| Agent Runtime | Python | Model adapters, agent loops, structured outputs, and role execution |
| Tool Gateway | Go | Tool registry, schema validation, authorization, execution routing, and audit |
| Knowledge Layer | PostgreSQL initially | Asset records, mission context, observations, and relationships |
| Evidence Engine | Go initially | Evidence metadata, provenance, hashes, storage references, and lifecycle |
| Verification Service | Python or Go | Independent validation of claims and evidence |
| Telemetry Pipeline | OpenTelemetry + adapters | Normalized events, traces, and operational telemetry |
| Execution Sandbox | Docker initially | Restricted execution environments for approved tools |

Technology choices are proposals and must be confirmed through Architecture Decision Records (ADRs), prototypes, and security testing.

### 3.3 Mission lifecycle

A mission should follow explicit, persisted states rather than an unbounded agent conversation:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> AwaitingAuthorization
    AwaitingAuthorization --> Approved
    AwaitingAuthorization --> Rejected
    Approved --> Planning
    Planning --> AwaitingApproval
    AwaitingApproval --> Executing
    AwaitingApproval --> Paused
    Executing --> Verifying
    Executing --> Paused
    Executing --> Cancelled
    Verifying --> Completed
    Verifying --> NeedsReview
    NeedsReview --> Planning
    Completed --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

Every transition must be validated by application code and recorded in an audit trail. A model response alone cannot change mission authorization or policy state.

## 4. Agent model

Agents are logical roles with explicit responsibilities, inputs, outputs, and permissions. They may run as separate processes later, but the MVP should avoid creating a service per agent without a demonstrated need.

| Agent role | Responsibility | Default access direction |
|---|---|---|
| Mission Commander | Track mission objectives, status, and operator decisions | Read mission state; request transitions |
| Architect / Planner | Decompose objectives into bounded tasks | Read scope and context; propose tasks |
| Asset Intelligence | Normalize authorized assets and observations | Asset inventory tools |
| Red Agent | Conduct approved security assessments | Only approved Red Team tools |
| Blue Agent | Investigate telemetry and suspicious activity | Read-only telemetry and case tools by default |
| Correlation Agent | Correlate assets, events, findings, and timelines | Read normalized records; propose links |
| Verification Agent | Independently validate findings and evidence | Read evidence; run permitted verification checks |
| Assurance Agent | Track fixes and controlled retests | Remediation and retest workflow tools |

Agent prompts and skills are not security boundaries. Permissions must be enforced outside the model.

## 5. Skills and tools strategy

VANTHOS will distinguish **skills** from **tools**:

- A **skill** is a versioned workflow definition: when to use it, prerequisites, scope requirements, steps, expected outputs, and stop conditions.
- A **tool** is a narrowly defined capability exposed through a typed schema and an enforceable handler.
- A **policy** determines whether a specific agent may invoke a tool for a specific mission and target.
- An **evidence record** captures what happened and what supports the result.

### 5.1 Skills to design for the Red Team

The following are proposed VANTHOS skill packages, inspired by workflow categories documented in ARTEX and STRIX. They are not copied skill files and are not yet implemented.

| Proposed skill | Purpose | Required controls |
|---|---|---|
| `authorized-scope-validation` | Validate authorization, target inventory, exclusions, and mission boundaries | Mandatory before any active assessment |
| `asset-inventory-review` | Review known assets and identify missing inventory context | Approved asset sources only |
| `web-application-assessment` | Organize a scoped web application security assessment | Approved target, rate and action limits |
| `api-security-assessment` | Review API authentication, authorization, input handling, and exposure | Approved API base URLs and test accounts |
| `source-code-security-review` | Review a supplied repository or source snapshot | Read-only source input by default |
| `owasp-coverage-review` | Track which applicable security categories were assessed or left untested | Honest coverage ledger; no false clean result |
| `finding-validation` | Reproduce and validate a suspected issue in a controlled environment | Safe proof requirements and approval gates |
| `remediation-retest` | Verify whether an approved fix resolves a finding | Explicit retest scope and before/after evidence |
| `red-team-reporting` | Produce a traceable assessment report | Findings must reference evidence and coverage |

### 5.2 Defensive and cross-team skills

| Proposed skill | Purpose |
|---|---|
| `telemetry-triage` | Normalize and prioritize supplied security events |
| `incident-timeline-building` | Build a time-ordered investigation timeline |
| `asset-event-correlation` | Connect telemetry to known assets and mission context |
| `suspicious-activity-investigation` | Investigate indicators using approved read-only sources |
| `evidence-collection` | Collect and register permitted artifacts with provenance |
| `red-blue-correlation` | Compare authorized test activity with defensive telemetry |
| `incident-reporting` | Produce an evidence-linked investigation report |

### 5.3 Initial tool catalog

The first release should expose a small, auditable set of tools. Tool names below are proposed VANTHOS interfaces, not claims of existing implementations.

| Tool family | Proposed tools | Initial permission model |
|---|---|---|
| Mission | `get_mission`, `list_objectives`, `request_task`, `request_approval` | Mission-scoped |
| Scope | `get_scope`, `validate_target`, `list_exclusions` | Read-only; policy-owned |
| Assets | `list_assets`, `get_asset`, `register_observation` | Tenant and mission scoped |
| Red Team | `run_approved_check`, `submit_test_observation` | Allowlisted; explicit authorization |
| Blue Team | `query_telemetry`, `get_event`, `create_investigation_note` | Read-only by default |
| Evidence | `register_evidence`, `get_evidence_metadata`, `link_evidence` | Provenance required |
| Findings | `submit_finding`, `get_finding`, `update_finding_status` | State transitions validated |
| Verification | `request_verification`, `record_verification_result` | Separate verifier identity |
| Assurance | `record_remediation`, `request_retest` | Approval and audit required |

**Tool execution rules:**

1. Validate the caller identity, tenant, mission, target, and policy decision on every call.
2. Validate arguments against a strict schema; reject unknown or malformed fields.
3. Use per-agent allowlists and least-privilege credentials.
4. Apply timeouts, concurrency limits, rate limits, and execution budgets.
5. Record the request, policy decision, execution result, and evidence references.
6. Treat tool output and target content as untrusted data; defend against prompt injection.
7. Never expose unrestricted host shell, Docker socket access, or arbitrary network access to an agent.
8. Require explicit human approval for high-impact or state-changing actions.

### 5.4 Extension model: MCP and external tools

MCP may be used as an integration protocol, not as an automatic trust mechanism. Each server and tool must be explicitly registered, reviewed, allowlisted, schema-validated, and constrained by mission policy. Tool descriptions supplied by external systems are untrusted metadata.

The project should prefer adapters around external scanners and telemetry sources rather than giving agents unrestricted access to their command interfaces.

## 6. Evidence, findings, and verification

VANTHOS will treat evidence as a first-class object, not as an incidental attachment to an agent message.

A proposed evidence record includes:

- `evidence_id`, `mission_id`, and optional `finding_id`
- Source type and source identifier
- Originating agent, integration, or operator
- Collection timestamp and collection method
- Content hash and storage reference
- Scope and asset association
- Chain-of-custody events
- Verification status and verifier identity

A content hash can help detect later modification; it does not prove the truth of an observation or guarantee immutable storage. Provenance, integrity, and factual validation must remain separate concepts.

A finding should move through a lifecycle such as:

`proposed → evidence_attached → pending_verification → confirmed | rejected | needs_review → remediation → retest → closed`

The agent that proposes a finding must not be the sole authority that confirms it.

## 7. Security architecture and threat boundaries

The platform itself is a security-sensitive system. Its threat model must cover malicious targets, prompt injection, compromised integrations, malicious or incorrect agent output, cross-tenant data access, credential leakage, sandbox escape, and abuse of authorized tools.

Minimum design requirements:

- Explicit authorization records and immutable mission scope snapshots.
- Deterministic policy evaluation outside LLM prompts.
- No agent-controlled policy changes or self-granted permissions.
- Per-tenant authorization and database isolation tests.
- Short-lived, scoped credentials where supported.
- Secret redaction in logs, traces, prompts, and evidence metadata.
- Non-privileged containers, read-only filesystems where possible, resource limits, and restricted egress.
- No Docker socket mounted into agent containers.
- Human approval for sensitive actions and external target execution.
- Kill switch, cancellation, timeouts, and bounded budgets.
- Audit logs for tool calls, policy decisions, approvals, and state transitions.
- Security tests for prompt injection and untrusted tool output.

Docker is a useful isolation layer, not a complete security guarantee. Deployment-specific controls and adversarial testing are required.

## 8. Proposed repository layout

The repository should grow incrementally. Directories should be added when there is code or documentation to put in them—not created as empty placeholders.

```text
VANTHOS/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── GOVERNANCE.md
├── ROADMAP.md
├── CHANGELOG.md
├── Makefile
├── docker-compose.yml
├── .env.example
│
├── docs/
│   ├── architecture/
│   │   ├── overview.md
│   │   ├── mission-lifecycle.md
│   │   ├── agent-model.md
│   │   ├── skills-and-tools.md
│   │   └── evidence-model.md
│   ├── adr/
│   ├── security/
│   │   ├── threat-model.md
│   │   └── authorization-model.md
│   ├── api/
│   └── i18n/
│
├── apps/
│   └── dashboard/
│
├── services/
│   ├── api/
│   ├── mission-engine/
│   ├── policy-engine/
│   ├── agent-runtime/
│   ├── tool-gateway/
│   ├── evidence-engine/
│   └── verification/
│
├── packages/
│   ├── contracts/
│   ├── domain/
│   ├── persistence/
│   ├── telemetry/
│   └── integrations/
│
├── agents/
│   ├── commander/
│   ├── planner/
│   ├── red/
│   ├── blue/
│   ├── correlation/
│   ├── verifier/
│   └── assurance/
│
├── skills/
│   ├── red-team/
│   ├── blue-team/
│   └── shared/
│
├── integrations/
│   ├── mcp/
│   ├── scanners/
│   └── telemetry/
│
├── lab/
│   ├── scenarios/
│   ├── vulnerable-apps/
│   └── fixtures/
│
├── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── security/
│   ├── agent-evaluation/
│   └── e2e/
│
└── .github/
    ├── workflows/
    └── ISSUE_TEMPLATE/
```

## 9. Data model — first domain boundaries

The first database design should begin with explicit tenant and mission ownership. Candidate entities:

| Domain | Initial entities |
|---|---|
| Identity and tenancy | `organizations`, `users`, `memberships`, `roles` |
| Authorization | `policies`, `policy_bindings`, `authorizations`, `approvals` |
| Environment | `assets`, `asset_relationships`, `scope_snapshots` |
| Mission | `missions`, `objectives`, `tasks`, `agent_runs`, `mission_events` |
| Agent and tools | `agent_definitions`, `skills`, `tool_definitions`, `tool_invocations` |
| Security outcomes | `findings`, `incidents`, `observations`, `remediations`, `retests` |
| Evidence and audit | `evidence`, `evidence_links`, `verification_runs`, `audit_logs` |

PostgreSQL is the proposed initial source of truth. Graph databases, message brokers, and distributed orchestration should only be introduced when measured needs justify their operational cost.

## 10. MVP roadmap

### Phase 0 — Foundation and design
- [ ] Confirm architecture decisions and system boundaries.
- [ ] Define threat model, authorization model, and mission state machine.
- [ ] Define typed API, agent, tool, and evidence contracts.
- [ ] Establish contribution, security, and release processes.

### Phase 1 — Mission and policy core
- [ ] Implement mission lifecycle and persistence.
- [ ] Implement deterministic policy evaluation.
- [ ] Implement approval and audit events.
- [ ] Implement a minimal agent runtime with mock tools.

### Phase 2 — Governed tool execution
- [ ] Implement Tool Gateway and tool registry.
- [ ] Implement strict schema validation and per-agent allowlists.
- [ ] Implement restricted local execution sandbox.
- [ ] Add budgets, cancellation, timeouts, and egress restrictions.

### Phase 3 — First Red + Blue lab
- [ ] Add a deliberately vulnerable local application.
- [ ] Add a bounded Red Team assessment skill.
- [ ] Add simulated defensive telemetry and a Blue Team investigation skill.
- [ ] Correlate test activity, observations, assets, and findings.

### Phase 4 — Evidence and independent verification
- [ ] Implement evidence registration and provenance.
- [ ] Implement finding lifecycle and independent verification.
- [ ] Produce a reproducible report with coverage limitations.
- [ ] Add remediation and controlled retest workflow.

### Phase 5 — Community preview
- [ ] Add the operational dashboard.
- [ ] Publish API and integration documentation.
- [ ] Add reviewed MCP and scanner adapters.
- [ ] Add multilingual UI foundations and community contribution workflows.

### MVP acceptance criteria

The MVP is not complete until a local scenario can demonstrate all of the following:

1. A mission cannot start without explicit scope and authorization.
2. Every tool call is checked by deterministic policy.
3. Agents cannot access tools outside their assigned allowlists.
4. A Red Team observation can be correlated with controlled Blue Team telemetry.
5. Every reported finding links to evidence and source provenance.
6. A separate verifier can confirm, reject, or request review of a finding.
7. The mission can be paused or cancelled and leaves an auditable record.
8. Tests demonstrate tenant isolation and the absence of unrestricted host access.

## 11. Explicit non-goals for the MVP

- Unrestricted pentesting of public or third-party systems.
- Autonomous exploitation without authorization and policy checks.
- Automatic production incident response or destructive remediation.
- Agent-controlled changes to authorization policies.
- A proprietary foundation model or model training pipeline.
- Kubernetes as a mandatory deployment dependency.
- Premature microservices, graph databases, or message-broker requirements.
- Claims of complete security coverage based only on a clean scan.

## 12. Research references and reuse policy

The following projects informed the architecture study:

- [ARTEX — BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)
- [ARTEX tool catalog](https://github.com/BaaRai/ARTEX/blob/main/agent/toolcatalog.go)
- [STRIX AI — usestrix/strix](https://github.com/usestrix/strix)
- [STRIX agent guide](https://github.com/usestrix/strix/blob/main/AGENTS.md)
- [STRIX penetration-testing skill](https://github.com/usestrix/strix/blob/main/skills/penetration-testing-with-strix/SKILL.md)
- [STRIX coding-agent integration guide](https://github.com/usestrix/strix/blob/main/docs/integrations/coding-agents.mdx)

This is an architectural study, not a declaration that code or skill files have been copied. Before reusing any implementation, prompt, skill, schema, or dependency, VANTHOS must inspect the exact source license, notices, provenance, transitive dependencies, and compatibility with AGPL-3.0. Attribution and license obligations must be preserved. No third-party code is included merely because its design is discussed here.

## 13. Internationalization

The project documentation is initially maintained in English. The product's intended language support is:

- **English** (`en`)
- **Brazilian Portuguese** (`pt-BR`)
- **Simplified Chinese** (`zh-CN`)

Chinese support is a product goal, not an implemented feature. The architecture should support externalized UI strings, locale-aware formatting, Unicode-safe persistence and search, and translated documentation.

## 14. Project status

VANTHOS is in the foundation and architecture stage. The next engineering milestone is to turn this design into reviewed ADRs, typed contracts, a threat model, and a reproducible local Red + Blue lab.

No feature should be described as implemented until it exists in the repository and passes its acceptance tests.

## License

VANTHOS is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE).

---

**VANTHOS — Autonomy with accountability. Evidence before claims.**

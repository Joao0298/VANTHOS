# VANTHOS

> **Autonomy without accountability is risk. Intelligence must be verifiable.**

**VANTHOS** is an open-source project for a unified security intelligence platform that aims to coordinate authorized offensive security assessments and defensive investigations through governed AI agents, verifiable evidence, and human oversight.

The project is being designed around one central principle:

**Every security action must be authorized, every important conclusion must be traceable, and every consequential operation must be governed.**

> [!WARNING]
> **Early-stage project:** VANTHOS is currently in its foundation and architecture phase. The architecture, capabilities, and roadmap described here are design goals, not claims that a working platform or production-ready security tools already exist.

## Vision

Security teams often work across disconnected tools and workflows: vulnerability assessment, penetration testing, telemetry analysis, incident investigation, evidence collection, remediation, and retesting.

VANTHOS aims to connect these activities through a shared mission model and evidence layer.

Rather than treating Red Team and Blue Team workflows as isolated products, VANTHOS is intended to let authorized testing and defensive investigation contribute to a common, auditable understanding of an environment.

## Core principles

- **Unified security intelligence:** connect authorized offensive assessments with defensive telemetry and investigations.
- **Evidence first:** associate findings and conclusions with traceable evidence, provenance, and integrity metadata.
- **Independent verification:** use a verification process separate from the agent that produced a finding or claim.
- **Governed autonomy:** enforce permissions, scope, budgets, and approval requirements through deterministic controls—not through an LLM's judgment alone.
- **Human accountability:** require explicit human approval for sensitive or consequential actions.
- **Continuous assurance:** support remediation tracking and retesting so that security work can be measured over time.

## Intended capabilities

The following capabilities describe the project's direction and will be delivered incrementally:

| Area | Intended responsibility |
|---|---|
| Mission orchestration | Define, schedule, monitor, pause, and audit security missions |
| Policy engine | Enforce scope, permissions, tool allowlists, budgets, and approval gates |
| Agent runtime | Coordinate specialized agents through typed, auditable messages |
| Red Team workflows | Perform authorized assessments in explicitly defined environments |
| Blue Team workflows | Analyze telemetry, investigate events, and build incident timelines |
| Correlation | Connect assets, observations, findings, incidents, and evidence |
| Evidence engine | Preserve provenance, timestamps, hashes, and verification status |
| Verification | Independently validate findings and distinguish confirmed results from hypotheses |
| Assurance | Track remediation and support controlled retesting |

## Proposed architecture

The initial design favors a **modular architecture** with clearly defined boundaries. Components may evolve as implementation and testing provide evidence for different choices.

| Component | Proposed technology | Responsibility |
|---|---|---|
| Mission Engine | Go | Mission lifecycle, orchestration, and state transitions |
| Agent Runtime | Python | Agent execution and model/provider integration |
| API | Go (initial proposal) | Authenticated application interface |
| Dashboard | Next.js + TypeScript | Mission operations, findings, evidence, and approvals |
| Persistence | PostgreSQL | Source of truth for missions, policies, events, and evidence metadata |
| Execution isolation | Docker (initial proposal) | Isolated execution environments with restricted privileges and network access |
| Integrations | MCP and controlled adapters | Explicitly allowlisted external tools and telemetry sources |
| Observability | OpenTelemetry | Traces, metrics, and operational diagnostics |

These are architectural proposals, not finalized implementation commitments. Detailed decisions will be recorded as Architecture Decision Records (ADRs).

### Logical agent roles

The system may use specialized roles coordinated by the Mission Engine:

- **Mission Commander:** coordinates the mission and tracks its objectives.
- **Architect:** decomposes objectives into bounded plans.
- **Asset Intelligence:** organizes authorized asset and environment context.
- **Red Agent:** performs approved offensive security tasks within the defined scope.
- **Blue Agent:** analyzes defensive telemetry and investigates suspicious activity.
- **Correlation Agent:** connects observations across agents and data sources.
- **Verification Agent:** independently checks findings and evidence.
- **Assurance Agent:** tracks remediation and retest outcomes.

These are logical responsibilities. They do not imply that every role will run as a separate service or autonomous process.

## Safety and authorization model

VANTHOS is intended for **authorized security work only**.

The design will prioritize:

1. Explicit authorization and a documented mission scope.
2. A deterministic policy layer that agents cannot override.
3. Least-privilege tool access and strict tool allowlists.
4. Human approval gates for sensitive operations.
5. Isolated execution with restricted privileges, resource limits, and controlled egress.
6. Secret isolation and protection against accidental credential exposure.
7. Auditable records of actions, approvals, findings, and evidence.
8. Mission cancellation and execution limits.

An AI model must never be able to expand its own scope, grant itself permissions, or bypass policy enforcement. Containerization alone is not considered a complete security boundary; isolation must be validated and strengthened through deployment controls.

VANTHOS is not intended to facilitate unauthorized access, indiscriminate scanning, or uncontrolled exploitation.

## Evidence and verification

A finding should not be treated as trustworthy merely because an agent generated it.

The planned evidence model will associate records with relevant context, such as:

- Evidence identifier and mission identifier
- Originating agent or integration
- Collection timestamp and source
- Collection method and relevant metadata
- Content hash and integrity checks
- Verification status and reviewer context

Hashes can help detect changes to collected artifacts, but they do not independently prove that the underlying observation is true or make storage immutable. VANTHOS will distinguish evidence integrity, source provenance, and factual verification.

## Development roadmap

The roadmap is provisional and will be refined as implementation begins.

- [ ] **Phase 0 — Foundation:** project governance, architecture decisions, contracts, repository conventions, and development environment.
- [ ] **Phase 1 — Intelligence Core:** mission lifecycle, persistence model, agent runtime, and typed agent communication.
- [ ] **Phase 2 — Governed Execution:** policy engine, approval workflow, tool gateway, and isolated lab execution.
- [ ] **Phase 3 — Unified Security:** initial Red Team and Blue Team workflows, controlled telemetry, and correlation.
- [ ] **Phase 4 — Evidence and Verification:** evidence records, provenance, independent verification, reporting, and retesting.
- [ ] **Phase 5 — Community Release:** dashboard, documentation, API stability, integrations, and reproducible lab scenarios.

### MVP boundary

The first milestone should be a reproducible local lab—not unrestricted testing against public systems.

The initial demonstration is expected to combine:

- A deliberately vulnerable application running locally.
- A controlled source of defensive telemetry.
- A bounded Red Team assessment.
- A Blue Team investigation of the resulting activity.
- Correlated findings with traceable evidence.
- A separate verification step and a human-readable report.

## Internationalization

The initial project documentation and development language is **English**.

The long-term product is intended to support:

- English (**en**)
- Brazilian Portuguese (**pt-BR**)
- Simplified Chinese (**zh-CN**)

Chinese-language support is a planned capability for the final product, not a feature currently implemented. Internationalization should be designed into the application from the beginning: externalized UI strings, locale-aware formatting, Unicode-safe storage and search, and translated documentation where practical.

## Repository status

VANTHOS is in its **early foundation stage**. The current priority is to turn the project definition into testable architecture, explicit security boundaries, and a small reproducible MVP.

Until those milestones are implemented and validated, the project should not be considered a production-ready security platform.

## Contributing

The project welcomes thoughtful discussion, architecture reviews, documentation improvements, and future code contributions.

Before implementation contributions are opened broadly, the repository will establish contribution guidelines, development instructions, security reporting procedures, and a clear review process.

Please do not submit real credentials, private customer data, or sensitive vulnerability details in public issues.

## Security

Please do not report exploitable vulnerabilities in public issues. A dedicated private reporting process and security policy should be established before the first public software release.

All testing performed with VANTHOS must have explicit authorization and a clearly defined scope.

## License

VANTHOS is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for the full license text.

---

**VANTHOS — Beyond detection. Beyond pentesting. Security intelligence that proves.**

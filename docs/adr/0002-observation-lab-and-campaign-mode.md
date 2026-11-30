# ADR 0002 — Observation Lab and Campaign Observation Mode

- Status: Accepted as the implementation direction
- Date: 2026-11-30
- Scope: VANTHOS core architecture
- Related stack: Go Mission Engine, Python Agent Runtime, Next.js UI, PostgreSQL, Docker

## Context

VANTHOS will combine the strongest complementary capabilities studied in ARTEX and STRIX. It must support long-running, multi-agent campaigns while preserving operator oversight, reproducible evidence, and a clear separation between observation and execution.

The operator requested a dedicated Observation Lab and a campaign mode in which agents can work through the campaign without emitting interim reports, producing a consolidated report at the end.

## Decision

Implement two distinct capabilities:

1. **Observation Lab** — an isolated, read-only environment for observing, recording, replaying, and auditing campaign activity.
2. **Campaign Observation Mode** — a campaign presentation/orchestration mode in which agents continue their permitted work and the user receives the consolidated report only after the campaign reaches a terminal state.

The mode MUST NOT disable policy enforcement, scope restrictions, budget limits, cancellation, approval gates, or critical safety notifications.

## Observation Lab

### Observer Agent

Create a dedicated `Observer Agent` with the following responsibilities:

- Subscribe to the Mission Engine's typed event stream.
- Observe agent lifecycle, task dispatch, delegation, retries, tool calls, policy decisions, evidence registration, finding transitions, and campaign completion.
- Maintain a time-ordered observation log with correlation IDs.
- Correlate events with mission, objective, task, agent, asset, tool, finding, and evidence identifiers.
- Detect missing telemetry, duplicated task execution, orphaned evidence, inconsistent state transitions, and coverage gaps.
- Produce an end-of-campaign observation summary and an audit appendix.
- Mark uncertainty and missing data; never invent events or evidence.

### Observer permissions

The Observer Agent is read-only. It MUST NOT:

- Invoke Red Team or Blue Team execution tools.
- Modify mission scope, target allowlists, credentials, or policy.
- Approve its own actions or another agent's privileged action.
- Alter, delete, or overwrite source evidence.
- Change task state or direct workers.

Deterministic policy services, not the Observer Agent, enforce safety and stop conditions.

### Observation data

Persist append-only event records containing at minimum:

- event_id, event_type, schema_version, occurred_at, received_at
- mission_id, campaign_id, objective_id, task_id, agent_id
- correlation_id, parent_event_id, causation_id
- actor_type, source_component, tool_id (when applicable)
- policy_decision_id (when applicable)
- evidence_refs, finding_refs, asset_refs
- redacted_payload and payload_hash

Secrets, access tokens, passwords, session cookies, and sensitive payloads MUST be redacted before persistence or report rendering. Preserve hashes and metadata where appropriate.

### Replay and audit

The lab must support chronological replay from persisted events, filtering by campaign/objective/agent/tool/finding, and export of a signed or integrity-checked observation manifest. Hashes establish integrity checks, not truth or immutability by themselves.

## Campaign Observation Mode

Add a campaign setting:

- `interaction_mode = interactive | observe_until_complete`

In `observe_until_complete`:

- Planner and Workers continue within the approved campaign scope.
- Agents may delegate, replan, retry bounded transient failures, and request new tasks.
- Toolsmith may propose tools, but newly created or modified tools remain quarantined until static checks, isolated tests, policy review, and explicit promotion.
- Skills may be selected dynamically from the approved registry; new or modified skills require provenance and review before activation.
- Intermediate narrative reports and routine finding notifications are buffered for the final report.
- The operator dashboard continues to show campaign health, elapsed time, budgets, current phase, and pause/cancel controls.
- The final report is generated only after all required tasks are terminal and evidence/finding verification has completed.

### Mandatory interruptions

The following MUST surface immediately even in observation mode:

- Scope mismatch or attempted scope expansion.
- Required human approval.
- Budget exhaustion or configured safety threshold.
- Sandbox escape, tool policy violation, or credential exposure.
- Critical system failure, evidence-integrity failure, or suspected destructive action.
- Operator pause or cancellation.

Observation mode is not a stealth mode and must not conceal activity from the authorized operator or suppress audit events.

## Campaign completion and final report

A campaign may be finalized only when:

1. All required tasks are completed, cancelled, or explicitly marked blocked/failed.
2. No worker remains active or waiting on an unresolved dependency.
3. Evidence references are persisted and integrity-checked.
4. Findings have a verification state or are explicitly marked unverified.
5. Coverage gaps, failed checks, and untested areas are recorded.
6. The Observer Agent has produced its observation summary.
7. A deterministic finalization check confirms the report inputs are complete.

The final report must include:

- Executive summary and campaign scope
- Authorization and policy profile used
- Objectives, methodology, and coverage
- Agent/task execution timeline and tool activity summary
- Findings grouped by severity and verification confidence
- Evidence index with provenance and integrity metadata
- False positives, rejected findings, and unresolved hypotheses
- Coverage gaps, blocked work, failures, and limitations
- Remediation guidance and retest status
- Resource/budget usage and campaign conclusion

The report generator must only cite persisted findings and evidence. It must distinguish confirmed, probable, unverified, and rejected results.

## Architecture boundaries

- Go Mission Engine owns campaign lifecycle, task state, budgets, and finalization.
- Go Policy Engine owns authorization and deterministic enforcement.
- Python Agent Runtime executes role-bound agents and emits typed events.
- Observer Agent consumes events through a read-only interface.
- PostgreSQL stores campaign state, event metadata, relationships, and report records.
- Evidence payloads use a controlled evidence store; agents cannot mutate stored originals.
- Next.js dashboard presents campaign controls, Observation Lab, replay, and final report.

## Acceptance criteria

- Observer Agent has no execution-tool bindings and cannot mutate campaign state.
- Every agent/task/tool/policy/evidence event is correlated to a campaign.
- Event records are append-only from application interfaces.
- Observation mode buffers routine updates but never suppresses mandatory safety/approval alerts.
- Campaign cannot finalize while required work is active or evidence references are unresolved.
- Final report contains evidence-backed claims and explicit coverage gaps.
- Pause and cancel remain available throughout the campaign.
- Unit, integration, replay, authorization, and failure-recovery tests cover the above.

## Security and licensing

This ADR authorizes implementation of VANTHOS-owned interfaces and original code. It does not authorize copying source code or skill content from reference repositories. STRIX is Apache-2.0; ARTEX is AGPL-3.0. Any direct ARTEX code reuse, derivative integration, distribution, or network-service deployment requires a separate license/compliance review. Prefer clean-room reimplementation of documented concepts until that review is complete.

## Consequences

The Observer Agent is not a second planner and does not control execution. Observation is a separate read-only plane. Campaign autonomy remains bounded by deterministic policy, and the final report becomes a reproducible artifact rather than a stream of unverified agent messages.

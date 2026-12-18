# PRAVĀHA AI Architecture Overview

## Status and safety scope

This is the revised Stage 1 architecture proposal, awaiting user approval.
It defines intended boundaries and contracts, not implemented behavior.
PRAVĀHA AI is a coordinated incident-intelligence demonstration platform.
Use synthetic or appropriately licensed demonstration data only. Do not
connect to real emergency infrastructure or execute real-world emergency
actions.

All recommendations remain advisory until the required human approval is
recorded. The platform must expose uncertainty, missing evidence, failures,
and provenance rather than presenting them as verified conclusions.

## Architecture

Use a cohesive modular application with a separately built web client. The
runtime consists of one central Supervisor Agent, specialized reasoning
agents, deterministic processing agents/services, a task registry, a
deterministic scheduler, shared validated workflow state, persistence, and
observability. The Supervisor chooses only the agents needed for the current
workflow and evidence; it does not invoke every agent by default.

LangGraph is the primary agent orchestration framework for graph state,
conditional routing, workflow pauses, and resumption. Application-owned
contracts and deterministic scheduler logic remain authoritative for task
eligibility, priorities, limits, retries, cancellation, and state transitions.
Use LangChain only for a specific integration or utility whose value is
measurable. Do not use CrewAI as a second production orchestration framework;
it may be compared in a separate research decision.

### Component and service boundaries

| Component | Responsibility and boundary |
|---|---|
| API/access layer | FastAPI endpoints, request validation, authentication/authorization enforcement, and versioned REST/WebSocket interfaces. It delegates business operations to services. |
| Incident and evidence services | Validate and normalize incident reports and files; manage incident, evidence, provenance, and source references. |
| Supervisor Agent | Interprets validated workflow state, selects necessary registered agents, builds/updates the graph plan, makes conditional routing decisions, and requests transitions through the workflow service. It cannot bypass task policy, directly change another agent's result, or approve consequential recommendations. |
| Reasoning agents | Investigation, Knowledge, Communication, and Verification agents produce typed, evidence-referenced results for assigned tasks. They cannot directly mutate shared workflow state or each other's outputs. |
| Deterministic processing | Data Processing validates/normalizes structured data; NLP Processing extracts entities; ML Inference runs approved models. These components return typed results and are not autonomous reasoning agents. |
| Task Scheduler | Deterministic service that evaluates priorities, dependencies, execution limits, deadlines, retries, idempotency, and cancellation; makes eligible tasks runnable and records outcomes. It is not an AI agent. |
| Workflow/state service | Validates and persists state transitions, task/result references, checkpoints, and resumable workflow state. It is the only write boundary for shared state. |
| Human Review | Explicit workflow checkpoint and authenticated reviewer action; not an AI agent. It blocks consequential completion until a permitted reviewer decides. |
| Monitoring | Observability service for structured logs, metrics, traces, health, and task/workflow status. It does not perform operational routing or mutate incidents. |
| Persistence/retrieval | PostgreSQL holds operational records and audit history. Add pgvector with the RAG milestone for embeddings and retrieval metadata. |
| Web dashboard | React, TypeScript, Vite, Tailwind CSS, and a chart library selected for dashboard needs. REST is the source for commands/queries; WebSockets provide live notifications that clients reconcile with persisted state. |

Keep the initial deployment modular and cohesive. Do not add Redis, Celery,
Kafka, microservices, or other infrastructure without a demonstrated,
documented requirement and an approved decision record.

## Runtime responsibility matrix

| Runtime component | Kind | Responsibility | Inputs | Outputs |
|---|---|---|---|---|
| Supervisor | Reasoning agent | Selects necessary agents, routes conditionally, plans dependencies, and requests approved workflow transitions | Validated workflow state, incident/evidence references, registered capabilities, prior task results | Task assignments, routing rationale, updated proposed state/next-step request |
| Investigation | Reasoning agent | Correlates evidence and identifies hypotheses, contradictions, and gaps | Incident context, selected evidence references, task instructions | Structured findings with evidence references, confidence/uncertainty, gaps |
| Knowledge | Reasoning agent | Retrieves relevant historical/demo knowledge and returns source-linked context | Query, scoped corpus, evidence and access policy | Ranked retrieval results with source references and retrieval metadata |
| Communication | Reasoning agent | Produces structured summaries or translations grounded in supplied evidence | Approved findings, evidence references, requested format/language | Structured summary/translation, claim-to-evidence links, uncertainty and omissions |
| Verification | Reasoning agent | Checks output claims against cited evidence and flags unsupported or conflicting claims | Candidate findings/summary, cited evidence references, verification criteria | Claim-level supported/unsupported/uncertain results and missing evidence |
| Data Processing | Deterministic processing service | Validates, normalizes, deduplicates, and extracts structured input fields | Validated request/file metadata and source data | Validation outcome, normalized record, stable evidence references or explicit error |
| NLP Processing | Deterministic processing service | Extracts configured entities using an evaluated NLP component | Normalized text and approved language/model configuration | Typed entities, spans/provenance, model/version and extraction metadata |
| ML Inference | Deterministic processing service | Applies approved classification/anomaly/duplicate models | Feature-validated records and model version | Typed predictions, scores, model/version metadata; never an unqualified conclusion |
| Task Scheduler | Deterministic service | Applies task eligibility, order, limits, retries, cancellation, and failure policy | Task registry, dependencies, workflow policy and resource availability | Runnable assignments, status transitions, timeout/retry/escalation events |
| Human Review | Workflow checkpoint | Collects authorized approve/reject/request-changes decision and rationale | Proposed consequential recommendation, supporting evidence, reviewer policy | Audited review decision; workflow resume, return, or stop request |
| Monitoring | Observability service | Emits and exposes operational health, logs, metrics, traces and queue/workflow status | Application events and instrumentation | Dashboards/alerts/diagnostics; no incident or workflow-state writes |

The Supervisor may choose a subset and sequence of these components per
workflow. Deterministic validation and policy checks are mandatory wherever
their contracts require them; dynamic selection does not bypass safeguards.

## Communication contracts

Define versioned Pydantic schemas before implementation. Persist messages or
durable references to them as required for audit and resumption.

| Contract | Required content |
|---|---|
| Agent request | Message ID, schema version, workflow/task IDs, sender and recipient, request type, typed payload/input references, constraints, and correlation/idempotency reference |
| Agent response | Message ID, schema version, workflow/task IDs, agent identity/version, typed result reference/payload, evidence references, completion metadata, and uncertainty/limitations |
| Task assignment | Task fields below, capability/agent assignment, execution deadline/limit policy reference, and idempotency key |
| Task result | Task/workflow IDs, status, typed output references, evidence references, agent/model version, start/completion timestamps, and validation status |
| Agent error | Task/workflow IDs, agent identity, stable error category, retryability, sanitized diagnostic details, timestamp, and correlation reference; never secrets |
| Evidence reference | Stable evidence ID, source URI or source-record ID, source type, provenance, content hash where appropriate, relevant span/time, access classification, and creation metadata |
| Workflow state | Schema version, workflow/incident IDs, lifecycle state, current graph checkpoint, validated input references, task/result references, pending review, revision/version, and timestamps |
| Human review decision | Review/workflow/task IDs, decision (approve/reject/request changes), authorized reviewer identity/role, rationale, evidence reviewed, and decision timestamp |

Every task includes task ID, parent workflow ID, assigned agent/component,
priority, dependencies, status, input references, output references, retry
count, creation timestamp, and completion timestamp (nullable until terminal).
Agents receive immutable input/result references. They do not edit another
agent's outputs. The Supervisor owns routing decisions; the workflow service
owns validated state transitions; only the assigned task owner may submit that
task's result.

## Workflow state and task lifecycle

Persist workflow state as a versioned, schema-validated snapshot/checkpoint
with append-only transition and audit records. A workflow moves through
`accepted`, `running`, `waiting_review`, and a terminal outcome such as
`completed`, `failed`, `cancelled`, or `escalated`. A rejected review can stop
the workflow or return it for revision according to an explicit policy.

Task lifecycle: `blocked` (dependencies unmet) -> `queued` (eligible) ->
`running` -> `succeeded`, `failed`, `cancelled`, or `escalated`. A task in
`running` can enter a retryable failure path and return to `queued` only within
its bounded retry policy. A review task/checkpoint pauses the parent workflow
as `waiting_review`; it is not an autonomous agent. Record timestamps for
creation, start, each attempt, and completion/cancellation.

Each state transition is validated against allowed transitions and written
atomically with its audit event and version. On resume, load the latest
consistent checkpoint, reconcile task records, and schedule only eligible
unfinished tasks. Use idempotency keys and unique constraints to make repeated
submission/delivery safe.

## Deterministic scheduling and failure handling

The scheduler is deterministic application logic, separate from LangGraph
agent reasoning. It:

- Chooses runnable tasks by configured priority and stable tie-breaking, after
  checking dependency success and workflow policy.
- Supports sequential and parallel tasks, conditional task creation, and
  execution/concurrency limits.
- Enforces task deadlines/timeouts, bounded retries, cancellation, idempotency,
  and failure escalation. Exact limits are configuration/ADR decisions, not
  assumed performance targets.
- Records every assignment, attempt, outcome, and policy decision.
- Stops dispatch on cancellation; running work receives cooperative
  cancellation where supported, and late results are rejected or retained as
  non-authoritative audit data rather than silently applied.

Failure policy:

1. Invalid request/file: reject before workflow execution with a structured
   validation error; do not create a success-shaped fallback.
2. Agent timeout/transient error: mark the attempt failed with a sanitized
   error, retry only if classified retryable and within policy.
3. Exhausted retries/non-retryable error: mark failed or escalated, preserve
   partial evidence/results, and expose the issue to the authorized operator.
4. Incomplete or schema-invalid output: reject result acceptance, record the
   validation failure, and retry only under bounded policy; otherwise escalate.
5. Unsupported/unverifiable findings: mark claims unverified, route to
   Verification or request additional evidence; do not represent them as
   verified or release a consequential recommendation without the required
   human checkpoint.
6. Cancellation: stop new task dispatch, request cooperative cancellation for
   running tasks, record final task outcomes, and retain resumable/auditable
   state according to policy.

## Data model and relationships

Logical entities (physical schemas and retention rules are finalized before
foundation implementation):

- `Incident` 1-to-many `Workflow`; holds normalized incident/demo input and
  lifecycle metadata.
- `Workflow` 1-to-many `Task`; records versioned state/checkpoints and links to
  its incident.
- `Task` self-references a parent task optionally and has many-to-many
  dependency edges to other tasks; is assigned to a registered
  `AgentCapability`/component and has attempts/results.
- `TaskAttempt` belongs to a task; records attempt number, timestamps, status,
  timeout/error category, and idempotency reference.
- `AgentMessage` belongs to workflow/task and records typed request, response,
  or error envelope, sender/recipient, schema version, and correlation ID.
- `Evidence` belongs to an incident or workflow and may be referenced by many
  task results, findings, claims, and review decisions; preserve provenance.
- `TaskResult` belongs to a task and references immutable output and evidence.
- `ReviewDecision` belongs to a workflow and proposed result; records reviewer,
  decision, rationale, and evidence references.
- `AuditEvent` belongs to the affected workflow and optionally task/reviewer;
  append-only record of transitions and actions.
- `KnowledgeDocument` and `Embedding` are introduced with RAG; document source,
  access metadata, content/version and embedding/model version are related to
  retrieved evidence references. pgvector is introduced at that milestone.

Enforce referential integrity, tenant/access scope if required by the approved
deployment design, uniqueness of idempotency keys within their scope, and
append-only audit behavior. Avoid retaining raw sensitive payloads when a
validated reference/provenance record is sufficient.

## API contract outline

Exact payload schemas and authentication details are approved as versioned
contracts in the foundation milestone.

| Interface | Purpose |
|---|---|
| `POST /api/v1/incidents` | Validate/accept a synthetic or licensed incident and start a workflow; accept an idempotency key |
| `GET /api/v1/incidents/{incident_id}` | Retrieve authorized incident summary and workflow status |
| `GET /api/v1/workflows/{workflow_id}` | Read current validated state, task graph/status, and checkpoint version |
| `GET /api/v1/workflows/{workflow_id}/tasks` | List task assignments, dependencies, attempts, and results |
| `POST /api/v1/workflows/{workflow_id}/cancel` | Request authorized workflow cancellation |
| `POST /api/v1/reviews/{review_id}/decision` | Submit an authorized approve/reject/request-changes decision with rationale |
| `GET /api/v1/evidence/{evidence_id}` | Retrieve an evidence record subject to access policy |
| `GET /api/v1/metrics` | Retrieve authorized aggregate operational/evaluation metrics, not sensitive content |
| `WS /api/v1/workflows/{workflow_id}/events` | Subscribe to status notifications; clients reconcile/replay using persisted workflow version/cursor |

Use structured error responses with stable error codes, field-level validation
details where safe, and correlation IDs. Authenticate and authorize every
protected operation, including WebSocket subscriptions and review actions.
Never expose provider credentials, raw internal diagnostics, or evidence
outside the caller's access scope.

## Technology decision records

These are planning decisions, not dependency installation instructions. Record
the rationale and re-evaluate compatibility, licensing, privacy, cost, and
operational impact when each dependency is introduced.

| ID | Decision | Status / rationale |
|---|---|---|
| ADR-001 | Python 3.12, FastAPI, Pydantic, SQLAlchemy, PostgreSQL | Accepted direction for typed API, domain persistence, and relational workflow records |
| ADR-002 | LangGraph is the primary production orchestration framework | Accepted; stateful graph and conditional routing suit supervisor-controlled workflows |
| ADR-003 | LangChain is optional; use only for measurable integration/utility value | Accepted constraint; avoid wrapper/dependency without evidence |
| ADR-004 | CrewAI is research comparison only, not a second production orchestrator | Accepted constraint; avoid competing workflow state and semantics |
| ADR-005 | Use deterministic in-application scheduling before introducing infrastructure such as Redis, Celery, or Kafka | Accepted starting point; revisit only with measured throughput, durability, or multi-worker requirements |
| ADR-006 | Pandas, NumPy, and scikit-learn for data handling/baselines; evaluate spaCy and/or Hugging Face for NLP | Accepted direction; specific NLP model/library follows documented evaluation |
| ADR-007 | React, TypeScript, Vite, Tailwind CSS for dashboard; choose chart library at dashboard milestone | Accepted direction; no chart dependency until UI needs are defined |
| ADR-008 | PostgreSQL; add pgvector only with RAG milestone | Accepted staged introduction |
| ADR-009 | Docker, Pytest, GitHub Actions for local packaging/testing/CI; AWS in deployment stage | Accepted direction; AWS service, region, and IaC remain deferred |
| ADR-010 | Provider-neutral LLM/embedding interface; choose provider/model after privacy, cost, availability, and output-format evaluation | Deferred to RAG milestone |

## Security and human approval

- Validate all request bodies, structured inputs, model outputs, and uploaded
  files. Define file type/size/content checks and safe storage before enabling
  uploads.
- Enforce authentication and role-based permissions for incidents, evidence,
  workflow cancellation, administration, and review decisions. Do not deploy a
  protected or public surface without approved access policy.
- Store secrets only in environment variables or an approved secret manager;
  never commit credentials. Redact secrets and minimize sensitive data in logs.
- Use synthetic or appropriately licensed data. Apply data minimization,
  access control, and documented retention/deletion policy.
- Make evidence provenance traceable through normalization, agent inputs,
  findings, generated claims, and human decisions.
- Require authorized human approval for consequential recommendations. Record
  reviewer, role, decision, rationale, timestamp, and evidence reviewed.
- Audit agent assignment/results/errors, workflow transitions, access to
  sensitive evidence, cancellation, and human decisions. Monitoring must not
  alter audit or workflow truth.
- Treat all model output as untrusted until schema, policy, and evidence checks
  pass. Do not permit free-form model text to invoke external actions.

## Testing and evaluation plan

Create a versioned synthetic evaluation set and label/ground-truth guidance
before reporting quality or performance. Capture a baseline first; do not
invent numeric thresholds or claim unrun tests. Agree acceptance thresholds
with the user after measuring the baseline and before release.

| Area | Measurable method |
|---|---|
| Agent task completion | Completed valid tasks / tasks assigned, segmented by agent, task type, and failure category |
| Agent handoffs | Correctly validated and correlated handoffs / handoffs attempted; include schema and evidence-reference validity |
| Workflow completion | Workflows reaching the expected terminal state / workflows started, segmented by route and injected fault |
| Scheduling/dependencies | Test generated DAGs and priorities; assert no task starts before successful dependencies, limits are respected, and deterministic tie-breaks are repeatable |
| Retry/recovery | Inject timeout, transient/permanent failure, invalid output, cancellation, and restart; measure policy-compliant retries, duplicate effects, and recovery/resumption outcomes |
| ML classification | Per-class precision, recall, and F1 on held-out labeled synthetic/licensed data; document class balance, split, confidence intervals where suitable, and model version |
| NLP entity extraction | Per-entity precision/recall/F1 with span-matching policy and language/model/version reported |
| RAG retrieval | Recall@k and/or MRR/nDCG on a reviewed query-relevance set; disclose corpus, query set, embedding/index version, and k |
| Summary factual consistency | Claim-level evidence support/contradiction/unsupported rate against reviewed reference claims; measure evidence-link completeness and human-judged factuality |
| Latency | End-to-end and per-component latency distributions with workload, concurrency, dataset, environment, and cold/warm conditions documented |
| Token usage/cost | Tokens and estimated/provider-reported cost per workflow and task, with provider/model/pricing date recorded |
| Human correction | Rate and category of reviewer edits/rejections/requests for evidence; report sample size and review protocol |
| Security/reliability | Automated authorization/input/file checks and fault tests; record reproducible findings and resolution status |

Use unit tests for contracts, policies, and deterministic components; integration
tests for API/database/workflow; fault-injection tests for scheduling and
resumption; frontend tests for access and state reconciliation; and end-to-end
tests over synthetic workflows. Performance targets are set only after
baseline experiments and an explicit approval.

## Unresolved decisions and risks

| Question/risk | Required resolution |
|---|---|
| Incident scenarios, schemas, languages, and labels | Define a small synthetic demonstration dataset and versioned contract before foundation/data milestones |
| Authentication and roles for local demo versus deployment | Define threat model, roles, identity mechanism, and access scope before exposing protected endpoints |
| LLM/embedding provider, model, privacy posture, budget, and availability | Compare candidates and record provider decision before RAG implementation |
| NLP framework/model and language coverage | Evaluate spaCy and Hugging Face candidates on approved data before selection |
| Scheduler persistence/worker model | Start with deterministic persisted DB-backed scheduling; measure bottlenecks before any broker/queue technology |
| WebSocket replay and event retention | Decide cursor/version semantics and retention before dashboard live updates |
| Database retention, deletion, and licensed-data provenance | Approve before non-synthetic data ingestion |
| Deployment region, AWS services, IaC, and operational ownership | Decide after local security/reliability validation |
| LLM factuality and retrieval limitations | Evaluation may reveal insufficient grounding; require abstention/escalation rather than relaxed evidence policy |
| Parallel development conflicts | Enforce task/file ownership and isolated branches/worktrees; shared contract changes have one owner |

## Architecture acceptance gates

- Every workflow state and agent/task envelope is validated against a versioned
  schema.
- Supervisor selection is conditional and auditable; deterministic policy
  checks cannot be bypassed by an agent.
- Dependencies, retries, limits, cancellation, failure escalation, and
  checkpoint resume have deterministic, testable behavior.
- Every generated finding/claim carries evidence links or an explicit
  unverifiable/unsupported status.
- Consequential recommendations remain blocked at the human-review checkpoint
  until an authorized decision is persisted.
- Evaluation baselines, datasets, methods, actual results, and limitations are
  recorded before thresholds or deployment claims are made.
- No production orchestration duplication or unapproved infrastructure is
  introduced.

# PRAVĀHA AI Project Plan

## Delivery and approval gates

Deliver one cohesive incident-intelligence product. The Lead Architect owns
contracts, dependency ordering, delegation, and integration. Each milestone
must produce acceptance evidence and a report; do not advance without user
review and explicit approval. Development-time agents are separate from the
runtime components in the product.

Current state: Stage 0 workspace inspection is complete. Stage 1 documents
have been revised per the user's engineering decisions and are awaiting review.
Do not begin Stage 2 until Stage 1 is explicitly approved. No application
implementation, package installation, or runtime agent implementation is
authorized by this planning document.

## Development-agent delegation matrix

These custom coding/research profiles are development assistants, not runtime
agents. Profile-specific instruction files and project-wide instructions are
Stage 2 deliverables and remain gated.

| Development agent | Ownership and file boundaries (planned) | Tools and responsibilities | Dependencies and deliverables |
|---|---|---|---|
| Lead Architect | Owns architecture/ADR docs and shared contract approval; coordinates all modules; does not concurrently edit another owner's implementation files | Workspace/code navigation, tests/builds, architecture review, delegation and diff review | Approves stable interfaces first; delivers assignments, contract decisions, integration reviews, and milestone reports |
| Research | Owns research notes/ADR proposals only; no application or dependency-manifest edits | Official documentation/web research, compatibility checks, bounded experiments only when approved | Receives a focused decision question; delivers sourced comparison of compatibility, performance evidence, complexity, cost, privacy, and recommendation |
| Backend | Owns assigned API, domain-service, persistence, migration, and backend-test modules; shared schemas only by explicit assignment | Python tooling, API/database tests, code navigation | Depends on approved API/domain contracts; delivers typed implementation, migrations if assigned, tests, and actual test report |
| Frontend | Owns assigned React/TypeScript UI and UI-test modules; does not alter server contracts | Node/Vite tooling, browser/UI tests, accessibility checks | Depends on approved API/event contracts and auth behavior; delivers tested dashboard views, integration report, and accessibility results |
| Orchestration | Owns supervisor/graph/task lifecycle modules and orchestration tests; scheduler policy changes coordinated with Lead Architect | Python/LangGraph tools, workflow/fault tests, graph tracing | Depends on workflow/task/message schemas and persistence contracts; delivers conditional routing, resumable workflow behavior, and test evidence |
| Data/ML | Owns ingestion, validation, NLP/ML modules, approved evaluation fixtures, and their tests; no unsanctioned dataset/model or shared contract edits | Python, pandas/NumPy/scikit-learn, evaluated spaCy/Hugging Face tooling, reproducible evaluation scripts | Depends on approved incident/evidence schemas and data policy; delivers validation/processing and measured baselines with limitations |
| GenAI/RAG | Owns provider adapters, retrieval/generation modules, RAG evaluation fixtures/tests; no secrets or unreviewed provider changes | Python, approved provider SDKs only when selected, retrieval/evaluation tools | Depends on evidence contracts, approved provider decision, and corpus policy; delivers grounded outputs, retrieval evaluation, cost/token reporting, and failure/abstention behavior |
| QA/Security | Owns cross-cutting test plans/fixtures and review findings; does not silently rewrite another agent's owned code | Pytest, frontend test runner, static/dependency/security analysis selected at relevant stage | Receives candidate changes and threat model; delivers reproducible defects, risk reports, coverage/evaluation evidence, and retest status |
| DevOps | Owns assigned Docker/Compose, GitHub Actions, environment-template, monitoring, and later deployment files; one owner for CI/dependency manifests | Docker, GitHub Actions, environment/config validation, later AWS tooling after approval | Local services/CI follow foundation decisions; AWS work depends on Stage 9 validation and deployment approval; delivers reproducible local/CI/deployment setup |
| Documentation | Owns architecture, ADR, API, test-result, operations, and user documentation; does not claim unverified implementation behavior | Workspace review, API/schema source inspection, diagram/documentation tooling if approved | Depends on reviewed decisions and actual implementation/test evidence; delivers synchronized documentation and milestone reports |

### Assignment contract

Every delegated task names its objective, accountable agent, exact owned files
or modules, prerequisites/dependency IDs, input/output contracts, required
tests, acceptance criteria, and expected deliverables. Coding reports list
files changed, technologies and dependencies actually used, test commands and
actual results, problems, integration risks, and remaining work. No agent
changes another agent's output directly; propose a typed follow-up/change
request and let the owner or Lead Architect coordinate it.

### Parallel work and Git strategy

The workspace currently has no Git repository. After Stage 1 approval and
completion/review of Stage 2, initialize Git and establish a planning/config
baseline before implementation.

- Use short-lived branches or separate worktrees for independent parallel
  coding tasks. Assign one owner per file set.
- Parallelize only after interfaces and prerequisites are approved. Do not
  parallelize tasks with overlapping files or unsettled shared contracts.
- Give shared schemas, dependency manifests, migrations, CI files, and
  integration points one named owner at a time; require Lead Architect review
  of changes.
- Keep commits focused, review complete diffs, run targeted tests, and merge
  only with acceptance evidence.
- Preserve existing/user work. Never commit secrets, credentials, private
  datasets, or local database state. Do not merge a task's claimed test status
  without verifying actual output.

## Dependency-aware roadmap

| Stage | Objective and deliverables | Dependencies and exit gate |
|---|---|---|
| 0 | Inspect environment/workspace and report available tools/repository state | Complete: empty workspace, no Git repository; Python 3.12.10 available via `py -3.12`; no dependencies/tests run |
| 1 | Approve coordinated architecture, service/agent boundaries, contracts, technology decisions, safety model, evaluation design, and risks | Revised [architecture overview](./architecture/overview.md) and this plan await explicit user approval; no Stage 2 until approval |
| 2 | Create project-wide Copilot instructions and reusable custom development-agent profiles; validate scope, ownership, and delegation rules | Requires Stage 1 approval; documents/config only; user review before foundation work |
| 3 | Initialize Git baseline; approve versioned API/domain/event schemas; implement foundation, auth/access baseline, persistence, and local test setup | Requires Stage 2 approval; finalize synthetic incident/evidence schemas, role policy, migrations, and local run contract |
| 4 | Implement supervisor, deterministic task registry/scheduler, graph state, persistence/resumption, retries, timeouts, idempotency, cancellation, escalation | Requires Stage 3 workflow contracts and persistence |
| 5 | Implement data/file validation, normalization, deduplication, NLP/ML components, and measured baselines | Requires Stage 3 data contract/licensing policy; orchestration integration uses Stage 4 task/result contracts |
| 6 | Implement provider abstraction, embeddings, pgvector retrieval, evidence-grounded outputs, and RAG/reliability/cost evaluation | Requires Stage 3 evidence/access contracts and Stage 5 corpus/model evaluation; provider choice recorded before integration |
| 7 | Implement investigation correlation, claim verification, human review checkpoint, audit decisions, and resume/revise paths | Requires stable Stage 4–6 task, evidence, and result contracts |
| 8 | Implement dashboard, charts, auth-aware views, live notifications, reconnect/reconciliation, and frontend tests | Requires approved API/event/auth contracts; no direct UI assumption about transient WebSocket delivery |
| 9 | Run integrated unit/API/database/workflow/UI/security/reliability/performance evaluation; fix evidenced defects and publish actual results | Requires Stages 3–8 integration; baseline experiments precede approved targets; user review before deployment |
| 10 | Prepare deployment and portfolio documentation; evaluate and implement approved AWS deployment | Requires Stage 9 local validation, security review, and explicit deployment approval; AWS service/region/IaC decisions recorded first |

## Evaluation and quality gates

Build a versioned synthetic or appropriately licensed evaluation set and
document labels, split strategy, and test methodology before reporting model
quality. Measure:

- Agent task completion and validated handoff success rates.
- Workflow completion by expected route and outcome.
- Scheduling correctness for dependencies, priorities, parallel limits,
  retries, cancellation, idempotency, and restart/resumption.
- Per-class ML precision, recall, and F1 on held-out labeled data.
- NLP entity extraction precision, recall, and F1 with a declared span policy.
- RAG Recall@k and/or MRR/nDCG on reviewed query-relevance judgments.
- Claim-level summary factual consistency, evidence-link completeness,
  unsupported/contradicted claims, and abstention behavior.
- End-to-end and component latency distributions under a documented workload.
- Token usage and provider-reported/estimated cost per task/workflow.
- Human correction/rejection/request-for-evidence rate and correction category.

Capture a baseline experiment before proposing numeric acceptance thresholds.
Agree thresholds with the user before release; report sample size, environment,
model/provider version, cost basis, limitations, and actual measured results.
Never invent benchmark, accuracy, or test results.

## Risk and decision register

- **Workflow consistency:** graph checkpoints and relational task records can
  diverge. Define atomic transition/checkpoint ownership and restart tests before
  multi-agent integration.
- **Dynamic routing:** model-selected agents can add unnecessary or unsafe
  work. Restrict selection to registered capabilities and policy-allowed
  transitions; log rationale and test conditional routes.
- **Scheduler scaling:** in-process/database-backed scheduling may not meet
  later throughput or multi-worker needs. Begin without extra infrastructure;
  measure queue wait, throughput, durability, and concurrency before considering
  Redis, Celery, Kafka, or another system.
- **Evidence quality:** synthetic or retrieved sources may be incomplete.
  Preserve provenance, represent uncertainty, and require abstention/escalation
  for unverifiable claims.
- **Provider/privacy/cost:** provider and embedding choices are unresolved.
  Evaluate data handling, availability, structured output, token/cost use, and
  failure behavior before the RAG milestone.
- **NLP/model suitability:** language coverage and evaluation labels are
  unknown. Select after a documented comparison on approved data.
- **Access and retention:** authentication roles, evidence scope, retention,
  and deletion need approval before any non-synthetic data or public deployment.
- **Realtime gaps:** WebSocket updates may be lost or duplicated. Persist event
  versions/cursors and reconcile client state from the API.
- **Deployment:** AWS services, region, IaC, monitoring ownership, and cost
  controls remain deferred until local validation.
- **Parallel integration:** conflicting edits can break contracts. Enforce file
  ownership, isolated branches/worktrees, and one shared-contract owner.

## Milestone report template

- **Completed / acceptance criteria:** deliverables with evidence.
- **Agent/profile:** accountable implementer and reviewers.
- **Technologies:** actually used.
- **Files changed:** exact files.
- **Dependencies:** additions/removals or none.
- **Tests/evaluations:** commands, actual results, and anything not run.
- **Problems:** encountered and resolution/blocker.
- **Integration risks:** remaining.
- **Remaining work:** next milestone, gated by explicit user approval.

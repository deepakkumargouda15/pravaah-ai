# PRAVĀHA AI Development-Agent Operating Model

## Purpose

This document defines how development-time Copilot agents collaborate on PRAVĀHA AI after Stage 1 approval. It is a Stage 2 configuration artifact, not an implementation of runtime agents or application behavior.

The authoritative architecture is `docs/architecture/overview.md`; the milestone and delegation baseline is `docs/PROJECT_PLAN.md`. Development agents must not redesign or silently modify either document.

## Development-agent responsibilities

| Agent | Primary ownership | Key restrictions |
|---|---|---|
| Lead Architect | Architecture review, task decomposition, assignment, integration compatibility, approval gates | No independent architecture redesign or reassignment of owned work |
| Research | Sourced technology comparisons and feasibility reports | No implementation, package installation, or dependency choice without approval |
| Backend | API, Pydantic, FastAPI, SQLAlchemy/PostgreSQL, backend tests | No independent frontend or shared-contract edits |
| Frontend | React/TypeScript UI, components, dashboards, integration and UI tests | No independent backend-contract changes or unnecessary dependencies |
| Runtime Orchestration | LangGraph routing, supervisor handoffs, state/checkpoints, retries and recovery | Scheduler remains deterministic application logic; no second production orchestrator |
| Data/ML | Ingestion, validation, Pandas/NumPy, Scikit-learn baselines and data/ML tests | No unlicensed data or invented metrics; baseline before advanced models |
| GenAI/RAG | Provider abstraction, prompting, retrieval, grounding and RAG evaluation | No assumed provider/key; no secret exposure or treatment of generated claims as evidence |
| QA/Security | Cross-cutting tests, security review, reliability and acceptance evidence | No silent edits to another owner's implementation; never claim unrun tests |
| DevOps | Docker/Compose, GitHub Actions, environment, observability and approved deployment | No paid/cloud resources or credentials without approval |
| Documentation | Verified technical, API, setup, operations and onboarding documentation | No invented behavior or overwrite of approved Stage 1 documents |

## Agent selection and delegation

The Lead Architect should create a task assignment for each work item. The assignment must name:

- objective and accountable owner;
- exact owned files or modules;
- prerequisite decisions and dependency IDs;
- input/output contracts;
- required tests and acceptance criteria;
- expected deliverables and unresolved-issue format;
- the next reviewer and approval gate.

Specialists may accept a task only within their stated ownership. Research reports inform decisions but do not themselves authorize implementation or dependency adoption.

The VS Code Copilot agent selector exposes profiles manually. Subagent invocation, automatic handoff, and parallel delegation depend on the installed Copilot environment and supported configuration. Agents must not state that these mechanisms are automatic until discovered and verified in the environment.

## Task assignment and handoff

1. The Lead Architect assigns one accountable owner per file set.
2. The owner confirms prerequisites and acceptance criteria before starting.
3. At handoff, the owner reports exact modified files, decisions, dependencies, test commands and actual outcomes, problems, integration risks, and unresolved issues.
4. The Lead Architect or assigned reviewer checks integration compatibility.
5. QA/Security independently reviews or tests a candidate change where required.
6. Documentation starts only after implementation/review evidence exists.
7. If a task requires another owner's file, the owner creates a typed change request. The receiving owner or Lead Architect performs the change or issues a reassignment.

No two agents should edit the same file concurrently. Handoffs contain enough evidence for the next specialist to proceed without guessing.

## Parallel versus sequential work

Independent tasks may proceed in parallel only when:

- interfaces and prerequisites are approved;
- file sets do not overlap;
- shared contracts have a named owner;
- branches/worktrees or current workspace coordination prevent overlapping edits.

Dependent tasks are sequential. Examples include:

- approved data/API contracts before backend, frontend, or ML implementation;
- approved workflow/task contracts before orchestration integration;
- stable evidence/provider contracts before RAG implementation;
- implementation and test evidence before documentation completion;
- Stage 9 integration evidence before deployment work.

## File ownership and shared-file restrictions

| Ownership area | Named owner |
|---|---|
| Architecture coordination and shared-contract decisions | Lead Architect |
| API/domain/persistence/backend implementation | Backend |
| React/TypeScript UI implementation | Frontend |
| LangGraph and workflow implementation | Runtime Orchestration |
| Data pipelines and ML/NLP implementation | Data/ML |
| LLM/provider/RAG implementation | GenAI/RAG |
| Cross-cutting tests and security review | QA/Security |
| Docker/Compose, CI, environment and approved deployment | DevOps |
| Verified implementation documentation | Documentation |
| Technical research notes and ADR proposals | Research |

Shared schemas, dependency manifests, migrations, CI files, and integration points have one named owner at a time. Shared-contract changes require Lead Architect review. Approved Stage 1 documents belong to the user/architecture review process and may not be overwritten through normal specialist work.

## Review and approval procedures

A deliverable is complete only when it has:

- reviewed scope and exact files;
- acceptance evidence;
- actual test or validation output when tests apply;
- reported dependencies and assumptions;
- integration and security risks;
- unresolved issues and required approvals.

The Lead Architect reviews integration compatibility. QA/Security reviews security, failure, retry, recovery, privacy, and test adequacy. Human approval is required before consequential architecture, provider, data, security, deployment, or milestone decisions.

An agent must not represent a specialist review or test as passed until evidence exists.

## Git branch and commit conventions

- Initialize or preserve the repository according to the approved Stage plan.
- Use short-lived branches or separate worktrees for independent work with disjoint file sets.
- Keep commits focused and review the complete diff.
- Commit only current task files; do not commit secrets, credentials, private data, or local database state.
- Use clear conventional-style subjects, for example:
  - `docs(stage-2): add development agent profiles`
  - `docs(stage-2): add agent operating model`
- Run targeted checks before committing and report actual results.
- Do not push or merge without explicit authorization.
- Never rewrite history or execute reset, rebase, force push, branch deletion, or similar destructive operations without explicit approval.

## Conflict resolution

1. Stop overlapping or conflicting edits.
2. Record the conflicting requirements, owned files, and architectural source.
3. The Lead Architect proposes the smallest contract-preserving resolution.
4. The affected owners review feasibility and integration risk.
5. Update a shared contract or ADR only through explicit assignment and approval.
6. Retest affected boundaries and rerun integration review.
7. Escalate unresolved consequential decisions to the user.

## Stage approval gates

Stage 2 ends only after:

- all ten `.agent.md` profiles exist;
- shared instructions exist;
- this operating model exists;
- YAML frontmatter and required names/descriptions are validated;
- agent ownership and restrictions are consistent;
- no application code or dependencies were introduced;
- Stage 1 documents remain unchanged;
- the Git status and current branch are reported;
- available/unsupported Copilot discovery features are disclosed accurately.

Profiles must not be described as usable until they appear in the VS Code Copilot agent selector and the final environment check confirms discovery.

No work may proceed to Stage 3 until the user explicitly approves Stage 2 completion.

## Required specialist report

Each specialist task report should contain:

- completed work and acceptance criteria;
- accountable agent/profile;
- technologies or tools actually used;
- exact files changed;
- dependencies added/removed or none;
- test and validation commands with actual results;
- problems and resolution;
- integration and security risks;
- remaining work and required approval.

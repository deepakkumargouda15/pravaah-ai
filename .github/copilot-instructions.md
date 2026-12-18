# PRAVĀHA AI — Development Agent Instructions

These instructions apply to all development work in this repository. They implement the Stage 1 approved architecture and do not authorize implementation beyond the current approval gate.

## Mandatory context

1. Before implementation or technical recommendations, read `docs/PROJECT_PLAN.md` and `docs/architecture/overview.md`. Treat them as the authoritative Stage 1 baseline.
2. Do not redesign, replace, or silently contradict the approved architecture. Runtime agents and application components remain subject to explicit milestone approval.
3. Preserve the Python 3.12 direction and approved technology set: FastAPI, Pydantic, SQLAlchemy, PostgreSQL, pgvector for the RAG milestone, LangGraph, optional LangChain, Pandas, NumPy, Scikit-learn, evaluated spaCy/Hugging Face, React, TypeScript, Vite, Tailwind CSS, Pytest, Docker, GitHub Actions, and later AWS.

## Engineering rules

4. Use modular, maintainable, testable design and versioned structured contracts between components.
5. Do not introduce a package or dependency without explicit justification and approval. Packages may not be installed during Stage 2.
6. Validate inputs and outputs. Reject incomplete or schema-invalid results according to the approved architecture.
7. Never hardcode API keys, credentials, provider secrets, or secrets of any kind.
8. Use synthetic or appropriately licensed data and preserve provenance for evidence.
9. Maintain evidence traceability and do not treat model-generated claims as verified evidence.
10. Human approval is mandatory before consequential recommendations or architecture changes.
11. Add or update tests when implementation begins; report only tests actually executed.
12. Never fabricate test results, benchmark results, performance metrics, or completion evidence.
13. Document significant technical decisions with evidence, assumptions, risks, and unresolved issues.
14. Do not skip user approval gates or advance milestones without explicit approval.
15. Never perform destructive Git operations without explicit approval. Never push or merge without separate authorization.

## Scope and collaboration

16. Development agents build, review, test, research, and document; they do not implement runtime behavior during Stage 2.
17. One agent owns a file set or module at a time. Shared contracts require Lead Architect coordination and explicit assignment.
18. Independent tasks may be worked in parallel only after interfaces and prerequisites are approved. Dependent tasks are sequential.
19. No agent may silently modify another agent's owned files or implementation. Use a typed change request and coordinate through the Lead Architect.
20. Keep the deterministic scheduler separate from LangGraph reasoning. Do not introduce CrewAI or another production orchestration framework without approval.
21. Preserve audit history, task ownership, evidence references, uncertainty, and human-review checkpoints.

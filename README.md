# CodePilot AI

CodePilot AI is a proposed AI-powered software engineering platform for turning requirements into well-designed applications and helping teams understand and evolve existing codebases.

## Vision

The platform is planned around two workflows:

- **Build from scratch:** clarify requirements, prepare and validate HLD and LLD, plan implementation, then generate and validate code.
- **Work with an existing repository:** map its architecture, dependencies and risks, then support reviewed, tested changes.

High-Level Design (HLD) and Low-Level Design (LLD) are intended to be versioned engineering deliverables with approvals and links to requirements, code and tests.

## Proposed technology stack

- **Backend:** Python, FastAPI
- **AI orchestration:** LangGraph with provider-independent LLM integration
- **Data:** PostgreSQL, pgvector
- **Code intelligence:** Tree-sitter, AST analysis, NetworkX
- **Background jobs:** Redis, Celery
- **Frontend:** React, TypeScript
- **Diagrams:** Mermaid
- **Execution:** isolated Docker sandbox
- **Version control:** Git, GitHub integration
- **Testing:** Pytest
- **Observability:** OpenTelemetry, Langfuse

These are initial proposals; see the documentation for alternatives and open decisions.

## Project blueprint

The `docs/` directory is planned to hold the project scope, system architecture, HLD, LLD, agent architecture, technology decisions, roadmap, benchmarking strategy, and design decisions.

The proposed monorepo layout reserves `apps/` for future applications, `packages/` for future capability boundaries, and `benchmarks/`, `config/`, and `infra/` for later specifications. This repository is currently at the blueprint stage: it contains no application implementation, configured external services, or runnable workflows.

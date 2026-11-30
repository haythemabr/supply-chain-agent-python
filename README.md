# Supply-Chain Agent — Python

A Python reference implementation of a simulated supply-chain agentic application informed by CoALA and Fan & Lan.

The project demonstrates how cognitive architecture, memory, planning, agent mechanisms, workflow orchestration, and persistence can be composed into a testable application operating against a deterministic supply-chain simulator.

**Project status:** M0–M6 implementation is complete. M0 was accepted following confirmation of a green GitHub Actions workflow on 2026-11-27. M6 acceptance remains subject to a complete green CI run and verification of its required evidence artifacts.

## Scope

The application implements one request-driven supply-chain agent operating against a deterministic simulated environment.

Its architectural boundaries are explicit:

- **CoALA architecture:** separates working, episodic, semantic, and procedural memory; internal cognitive operations; and external observation and action.
- **Fan & Lan mechanisms:** implements B1, B2, B3, B4, and B6 as separately identifiable and testable services.
- **Planning:** provides sequential CoT-style planning, bounded ToT-inspired search, and domain-grounded RAP-inspired Monte Carlo tree search.
- **Runtime:** uses LangGraph for graph state transitions, routing, subgraphs, interruptions, and checkpoint integration.
- **Model integration:** uses LangChain interfaces and structured-output adapters.
- **Domain authority:** keeps business rules, feasibility, permissions, and external-effect boundaries in application services.

Planning strategies are independent components, not features supplied by the orchestration framework. The graph coordinates execution but does not replace the cognitive architecture or domain services.

## Scope limitations

This is an educational engineering reference built around a simulator.

It does not claim:

- Integration with live ERP, WMS, or other enterprise systems.
- Production deployment or production readiness.
- Live execution of supply-chain operations.
- Paper-exact reproduction of every CoALA or Fan & Lan mechanism.
- Measured adaptive improvement or calibrated uncertainty.
- Implementation of B5/GraSP.
- Automatic activation of learned policies.

Synthetic scenarios and automated tests validate specified software behavior. They do not establish real-world operational effectiveness.

## Technology stack

| Component | Version / technology |
|---|---|
| Python | 3.13 |
| Dependency management | uv |
| Workflow orchestration | LangGraph 1.2.24 |
| Model integration | LangChain 1.5.2 |
| Initial provider adapter | langchain-openai 1.8.5 |
| PostgreSQL checkpoint integration | langgraph-checkpoint-postgres 3.2.1 |
| Database | PostgreSQL 16 |

Direct dependencies are pinned in `pyproject.toml`. The `uv.lock` file records the resolved dependency graph and artifact hashes.

## Repository setup

Requirements:

- Python 3.13
- uv
- PostgreSQL 16 for database integration tests

Install the locked dependencies:

```bash
uv sync --all-groups --locked

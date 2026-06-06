# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
specs/002-teaching-agent/plan.md
<!-- SPECKIT END -->

## Project
Multi-agent AI Tutor. Python 3.11. Event-driven via Kafka.
All agents communicate through Kafka topics only — no direct inter-agent calls.

## Agents and Status
- Backend Service    — API + WebSocket layer (receives HTTP/WS, publishes to Kafka, streams to UI)
- Planner Agent      — Workflow orchestrator (Feature 002)
- RAG Agent          — Document retrieval + context enrichment (Feature 001, COMPLETE)
- Teaching Agent     — Learning material generation + streaming (Feature 003, IN PROGRESS)
- Quiz Agent         — Quiz generation + evaluation (Feature 004, PLANNED)

## Architecture
- project/schemas.py       — ALL shared pydantic v2 schemas (every agent imports from here)
- rag_agent/               — Feature 001 (COMPLETE)
- planner_agent/           — Feature 002
- teaching_agent/          — Feature 003 (IN PROGRESS)
- quiz_agent/              — Feature 004 (PLANNED)

## Kafka Topics (complete list)
init-planner, rag, rag-complete, teaching, material-compiled, stream-tokens, clarify-user-level, quiz, evaluation

## Teaching Agent Contract (Feature 003)
- Consumes: `teaching` (TeachingRequest — enriched context from RAG + user study request)
- Produces: `stream-tokens` (TeachingToken — live per-token stream)
- Produces: `material-compiled` (CompiledMaterial — triggers Planner to continue)
- spec.md is LOCKED — no changes without team consultation

## Constitution (non-negotiable, check before every PR)
- Code Quality Gate: linting + formatting + static analysis must pass
- Testing Gate: every behavior change needs tests; TDD required (tests first)
- UX Consistency Gate: Markdown output format, section structure, error labeling
- Performance Gate: token stream lag <= 200ms; define generation latency budget
- Simplicity Gate: prefer simplest architecture; structured diagnostics required

## Speckit Workflow Commands
- /speckit.constitution    update or review the constitution
- /speckit.specify         generate spec.md (DONE for Feature 003 — do not re-run)
- /speckit.plan            generate or update plan.md
- /speckit.tasks           generate tasks.md from plan.md
- /speckit.implement       implement tasks one at a time

## Implementation Rules
- NEVER write code to disk without explicit "Approved. Write to disk."
- ALWAYS show diff before any file write
- ONE task at a time — do not skip ahead
- TDD: write tests BEFORE implementation for every task
- Run `pytest` after every task; do not proceed if tests fail
- New schemas go in project/schemas.py, not in agent-specific files
- Kafka config from env vars (KAFKA_BOOTSTRAP_SERVERS, KAFKA_CONSUMER_GROUP_ID)
- LLM config from env vars via config.py (never hard-coded)

## Test Command
pytest teaching_agent/tests/      # Teaching Agent tests
pytest                            # all tests from repo root
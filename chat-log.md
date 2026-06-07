# Chat Log — Teaching Agent (Feature 002) Planning Session

**Date**: 2026-06-06 → 2026-06-07
**Branch**: `002-teaching-agent_nandan`
**Scope**: Review and refine `specs/002-teaching-agent/plan.md` against the locked `spec.md`.
**Files touched on disk this session**: `specs/002-teaching-agent/plan.md` (one edit), `chat-log.md` (this file).

---

## Current Disk State (as of this log)

- `specs/002-teaching-agent/plan.md` — **synchronous, JSON-only** plan + an added
  **"Behavior Rules and Requirement Clarifications"** section. This is the only code/spec write
  made this session.
- A **Kafka/streaming pivot** of `plan.md` has been **drafted and shown, but NOT written** —
  it is awaiting explicit approval.
- `spec.md` — **untouched** (locked).
- No `teaching_agent/` source code exists. No `tasks.md` exists. Nothing committed this session.

---

## Prompts Given (paraphrased, in order)

1. Read CLAUDE.md, constitution, `schemas.py`, `spec.md` (read-only/locked), and `plan.md`;
   report what is complete and what is missing. Do not write; do not suggest spec changes.
2. Summarize the key requirements, Kafka contracts, and acceptance criteria from `spec.md` in
   bullet form. Do not change anything.
3. Compare `plan.md` against `spec.md`. For each requirement: is it addressed? if yes, is the
   approach sound (tech stack, schema location, constitution gates)? if no, what plan section
   needs expansion? Do not change anything.
4. Add missing sections to `plan.md` for FR-008, FR-007, FR-003, FR-005/006, and untraced edge
   cases. Show the diff first; do not write to disk.
5. "Approved. Write the changes to plan.md."
6. Provided a 10-item checklist (Kafka/streaming-oriented). Instruction: once all boxes are
   checked, `git add` + `git commit` the plan.
7. (Decision prompt response) Chose **"Pivot plan to Kafka"** when asked how to resolve the
   checklist-vs-locked-spec conflict.
8. Summarize the whole conversation as a structured log and save as `chat-log.md` in the root.

---

## Stages and Outcomes

### Stage 1 — Discovery / Read-only review
- **Outcome**: Found the Teaching Agent specs live under `specs/002-teaching-agent/`, **not**
  `003-teaching-agent` (CLAUDE.md mislabels it as Feature 003; the `003` paths do not exist).
- Planning artifacts present and complete through Phase 1: `spec.md`, `plan.md`, `research.md`,
  `data-model.md`, `quickstart.md`, `contracts/teaching-agent-contract.md`, `checklists/requirements.md`.
- **Missing**: `tasks.md` (Phase 2), the entire `teaching_agent/` source tree, the Teaching
  schemas in `project/schemas.py` (only RAG schemas exist), and all tests.
- **Key finding flagged**: CLAUDE.md describes a Kafka, event-driven, per-token **streaming**
  agent; the locked `spec.md` describes the **opposite** (synchronous, JSON-only, no Kafka).
  Contradiction surfaced, not resolved.

### Stage 2 — Spec summary
- **Outcome**: Summarized FR-001..FR-018, acceptance scenarios, success criteria (SC-001..007),
  and edge cases.
- **Key finding**: `spec.md` contains **no Kafka contracts at all** — it explicitly scopes the
  agent as synchronous and JSON-only. The only contracts are in-memory Pydantic entities
  (`TeachingAgentInput/Output`, `TeachingContent`, `OutputMode`, `TeachingMetadata`).

### Stage 3 — Plan vs Spec comparison
- **Outcome**: ~15 of 18 FRs addressed and sound; tech stack (Python 3.11, pydantic v2,
  LiteLLM), schema location (`project/schemas.py`), and both constitution gates verified.
- **Gaps identified**: FR-008 token-ceiling semantics (completion vs total), FR-007 Mermaid
  validation depth (regex vs true parse), FR-003 mode-authoritative rule (absent),
  FR-005/006 per-mode diagram rules (only in data-model), and untraced edge cases.
- Confirmed `plan.md` is consistent with `spec.md`; the Kafka conflict is CLAUDE.md-vs-spec.

### Stage 4 — Draft clarifications diff
- **Outcome**: Produced a unified diff adding a "Behavior Rules and Requirement Clarifications"
  section. Shown for review; not written.

### Stage 5 — Write clarifications to plan.md
- **Outcome**: **WRITTEN TO DISK.** Inserted the section between "Structure Decision" and
  "Complexity Tracking". Only `plan.md` changed; `spec.md` untouched.

### Stage 6 — Checklist evaluation + commit gate
- **Outcome**: Evaluated the 10-box checklist against the actual `plan.md`. **5 pass / 5 fail.**
  - Pass: module structure; LLM via `llm_client.py`; end-to-end latency budget; pre-research
    gate; post-design gate.
  - Fail (all Kafka/streaming): `TeachingRequest/Token/CompiledMaterial` schemas; Kafka consumer
    mirroring rag_agent; ≤200ms stream-lag budget; `material-compiled` `status: failed` error
    path; streaming/compilation separation.
- **Did NOT commit** — the commit was gated on all boxes, and the 5 failures cannot be made true
  without contradicting the locked spec. Refused to fabricate checks. Raised a decision question.

### Stage 7 — Pivot decision + Kafka draft
- **Decision**: User chose **"Pivot plan to Kafka."**
- **New material finding**: **No Kafka exists anywhere in the repo** — zero references in any
  `.py`, no Kafka library in `requirements.txt`, and **`rag_agent` has no Kafka consumer pattern
  to mirror** (it is a synchronous `argparse` CLI module using LangGraph internally). Box 3's
  "mirror rag_agent pattern" is therefore not literally satisfiable.
- **Outcome**: Drafted a full Kafka/streaming replacement of `plan.md` (consumes `teaching`,
  produces `stream-tokens` + `material-compiled`; streaming.py vs compiler.py separation; new
  `kafka-python` dependency; ≤200ms stream-lag + per-mode latency budgets; `material-compiled`
  `status: failed` error path; env-var Kafka config). **Shown for review; NOT written.** Awaiting
  "Approved. Write to disk."

---

## Key Decisions and Rationale

| Decision | Rationale |
|---|---|
| Treat `spec.md` as read-only/locked throughout | CLAUDE.md: "spec.md is LOCKED — no changes without team consultation." |
| Only ever edit `plan.md`, never `spec.md` | Honor the lock while still refining the plan. |
| Token ceiling = **completion tokens** (via `max_tokens`) + separate context input guard | `max_tokens` caps completion only, not prompt+completion; makes SC-005 deterministic and `tokens_used` unambiguous. |
| Mermaid validation = **regex structural check (v1)**, labeled a known limitation | Sufficient to block common malformed output; a full parser is deferred. |
| Beginner diagram failure → retry once, then minimal valid template | Taken from the contract's error-handling section; beginner requires non-null diagram. |
| Did NOT commit despite the instruction to | Commit was gated on "all boxes checked"; 5 were false. Committing would misrepresent verification. |
| Surfaced the no-Kafka / rag_agent findings before writing the pivot | Reality contradicts the checklist's premise; flagged instead of silently producing a plan that claims to mirror a nonexistent pattern. |

---

## Deviations from plan.md (and reasons)

1. **Token-ceiling interpretation** — `plan.md` originally said ceilings are "enforced at the
   LiteLLM call level" without defining completion vs total. The added clarification pins this to
   **completion tokens**, a narrower reading than the spec's "total tokens consumed" wording.
   *Reason*: only completion tokens are enforceable via `max_tokens`; the difference is bounded
   by a context input guard. **This is a documented interpretation gap with the spec.**
2. **Mermaid validation depth** — `plan.md` says "regex-based structural check"; the spec
   (FR-007) says "validate Mermaid diagram syntax." The clarification keeps the regex approach as
   an explicit v1 limitation. *Reason*: pragmatic; full parse deferred.
3. **Proposed Kafka/streaming pivot (NOT yet on disk)** — a **major** deviation: the drafted
   rewrite makes `plan.md` event-driven and streaming, which **directly contradicts the locked
   `spec.md`** (JSON-only, no streaming). *Reason*: user chose "Pivot plan to Kafka" to satisfy
   the CLAUDE.md architecture checklist. **Blocked on team sign-off to unlock the spec.** A
   divergence banner is included in the draft.

---

## Outstanding / Next Actions

- **Unresolved governance conflict**: CLAUDE.md (Kafka/streaming) vs locked `spec.md`
  (synchronous/JSON). Requires team consultation to unlock and reconcile `spec.md` before the
  pivot can legitimately proceed.
- **Pending approval**: write the drafted Kafka `plan.md`? (awaiting "Approved. Write to disk.")
- **Pending decision**: whether/how to `git add` + commit `plan.md`, and with what message given
  the spec divergence.
- Not started: `/speckit.tasks` (`tasks.md`), `teaching_agent/` implementation, new schemas in
  `project/schemas.py`, adding a Kafka client to `requirements.txt`.

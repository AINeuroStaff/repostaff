# Spec-Driven Development (SDD) for AI Agents

> **At maturity levels L3–L5, an agent operating without an up-to-date specification cannot preserve existing system behavior—when adding a new feature, it will simply rewrite adjacent behavior to whatever is easiest.**

---

## 1. Why "Vibe Coding" Breaks at Scale

Working with LLM agents introduces a structural constraint: **agents have no persistent memory across sessions, and their attention degrades in large contexts**. When source code is the only source of truth:
* When modifying a module, the agent sees *how* it is written, but not *why* it was designed that way or which business invariants it protects.
* While fixing a bug or adding a feature, the agent easily breaks existing behavior unless those invariants are pinned in specifications and tests.
* In long dialogues, reasoning semantics "freeze" inside the model's KV Cache, causing the agent to rationalize bugs and bend requirements to match its own code.

**Spec-Driven Development (SDD)** in `RepoStaff` inverts the workflow: verifiable specifications and acceptance benchmarks are the primary artifacts, while code is a replaceable derivative.

---

## 2. Hierarchy of Sources of Truth

Whenever documents contradict each other, agents follow an explicit, numbered priority order:

```text
1. docs/constitution.md           ──▶ Immutable principles (backed by automated tests)
2. docs/domain/rules.md (D-*)     ──▶ Owner's mandatory decisions overriding raw sources
3. specs/features/FEAT-*/spec.md  ──▶ Functional (R-*) and non-functional (NFR-*) requirements
4. docs/architecture/, api/, data/──▶ Contracts, data schemas, and module boundaries
5. docs/adr/decisions-log.md      ──▶ Decision history (ADR-*, A-*, OQ-*)
6. tests/test-data/golden/        ──▶ Immutable acceptance benchmarks
```

**Core Rule:** Raw client documents (`docs/*/sources/`) are strictly read-only. All contradictions are resolved *before* coding begins in the "Mandatory Decisions" section (`D-1...D-N`).

---

## 3. Specification & Atomic Task Plan Format (`tasks.md`)

To act as an executable contract for agents, specifications follow a deterministic structure:

### Requirement Format (`R-*` and `NFR-*`)
Every functional requirement carries a unique ID and follows a strict *trigger → system behavior → acceptance test* structure:
> **`R-BILL-04`**: When a duplicate webhook event arrives with an existing `event_id`, the system must return `HTTP 200 OK` without crediting funds twice or creating a duplicate ledger entry.  
> **Acceptance:** Integration test `test_duplicate_webhook_idempotency`.

### Atomic Task Format (`tasks.md`)
Feature specs are decomposed into small tasks (1–2 modules) executable within a single clean context window:
```markdown
- [ ] **T2.3 Fee calculation per tariff.** `src/core/fees.py`: implement strictly per **D-1** and **R-BILL-02**. Deps: T2.1. Done when: D-1 matrix is covered by parameterized tests; `make check` is green.
```

Every task line provides complete local context so the agent does not waste tokens searching the repo:
* Completion status `[ ]` / `[x]`;
* Cross-cutting ID `T2.3` (used as the Git commit message prefix);
* Direct links to target files, `D-*` rules, and `R-*` requirements;
* Explicit dependencies (`Deps:`);
* Verifiable completion criteria (`Done when:`), from which the agent writes failing tests first (TDD).

---

## 4. Decision Log & End-to-End Traceability

While specifications capture intended behavior, micro-decisions inevitably arise during implementation. To keep rationale out of ephemeral chat logs, every project maintains a **Decisions Log (`docs/adr/decisions-log.md`)**:

* **`ADR-N` (Accepted Decisions):** Records the chosen option, rationale, and **author** (`owner` / `architect` / `autonomous — pending owner review`). Superseded decisions are never deleted; they are marked `Superseded by ADR-M`.
* **`A-N` (Assumptions):** Temporary hypotheses logged with an explicit verification method.
* **`OQ-N` (Open Questions):** Ambiguities escalated to the Owner; once answered, they convert into `ADR` entries.

Through cross-cutting IDs (`EPIC` → `FEAT` → `R-*` / `D-*` → `ADR-*` → `T*` → commit → test), any line of code can be traced back to its exact business justification months later.

---

## 5. Specs vs. Prototypes: Avoiding "Paper Bureaucracy"

A classic SDD failure mode is trying to write a rigid spec in a vacuum before stakeholders know what they want. `RepoStaff` solves this in two ways:
1. **Pre-Spec Discovery / Prototyping ("Phase -1"):** For ambiguous UI/UX flows, teams can build a rapid throwaway HTML/JS prototype, align on inputs/outputs with the Owner, and lock those contracts into `specification.md` and `contracts.md`.
2. **Continuous Sync (`docs-keeper`):** Specs do not rot after launch. At every `CHECKPOINT`, the `docs-keeper` role audits code, tests, and docs for drift, while incremental updates flow through `specs/changes/CHG-NNN.md`.
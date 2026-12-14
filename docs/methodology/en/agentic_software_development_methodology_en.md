# Agentic Software Development: Project Organization Methodology

**How to structure a repository and workflow so AI agents (Claude Code, Codex, and similar tools) drive development, manage the codebase, and maintain the project.**

| Field | Value |
| :--- | :--- |
| **Target Audience** | Product owners, tech leads, or developers who want AI agents to write, verify, and maintain code |
| **Foundation** | Generalized experience from a real-world project built by agents from an empty folder to launch readiness |
| **How to Read** | Parts 1–2 — how it works; Part 3 — rationale; Parts 4–6 — how to replicate; Appendices — structure, base files, and bootstrap prompt |

> © Vladimir Dubinin, November 2026. Attribution is required when using this methodology.  
> Vladimir Dubinin | +7 (950) 839-66-39 | Telegram: [@AI_NeuroStaff](https://t.me/AI_NeuroStaff) | SmallTiger@mail.ru

---

## Table of Contents

* [Introduction](#introduction)
* [Part 1. Core Idea](#part-1-core-idea)
* [Part 2. System Anatomy](#part-2-system-anatomy)
* [Part 3. Rationale: Why Each Practice Matters](#part-3-rationale-why-each-practice-matters)
* [Part 4. Deployment Manual: Step-by-Step](#part-4-deployment-manual-step-by-step)
* [Part 5. Field Lessons & Common Mistakes](#part-5-field-lessons--common-mistakes)
* [Part 6. Checklists](#part-6-checklists)
* [Glossary](#glossary)

Appendices are provided in separate files:
* [Appendix 1. Recommended Project Structure](01-appendix-structure.md)
* [Appendix 2. Base File Templates](02-appendix-base-files.md)
* [Appendix 3. System Bootstrap Prompt](03-appendix-bootstrap-prompt.md)

---

## Introduction

### What Is an "Agentic Development System"?
It is not an "IDE with a chat." It is a set of files, rules, and automated checks inside which an agent:
1. finds on its own which task to execute next;
2. locates the relevant requirements and past decisions;
3. writes the test first, then the code;
4. runs checks and never commits red builds;
5. logs every new decision with its rationale;
6. hands off work to an independent reviewer at checkpoints and stops for human approval;
7. leaves everything needed for the next session to resume without memory of the previous conversation.

### Proven Results
In practice, a project built with this methodology went from an empty folder to a launch-ready service in a few working days: 7 phases, ~70 commits, ~70 logged decisions, and 1,000+ tests. Work ran in both unattended and human-gated modes. When sessions hit spend limits, subsequent sessions resumed from the exact same spot with zero loss.

> The value of this methodology is not raw speed. It is that every agent step is verifiable, justified, and recoverable.

---

## Part 1. Core Idea

### 1.1. The Repository Is the Agent's Operating Environment
An agent has no cross-session memory, no "company culture," and no colleague to tap on the shoulder. Every session starts from zero. Therefore, everything that matters must live in files, have one canonical location, and be reachable within a couple of hops from the entry point.

Root rule:
> If there is no basis in the repository, do not invent a rule. Formulate an assumption and log it. If the question involves money, user-facing copy, personal data (PII), or irreversible actions — stop and ask.

### 1.2. Three Questions the Repository Always Answers
| Agent Question | Where to Find the Answer |
| :--- | :--- |
| **What should I do now?** | `specs/features/FEAT-NNN-.../tasks.md` — first open task with satisfied dependencies |
| **By what rules?** | `AGENTS.md` → `docs/constitution.md` → `agents/policies/` → task skill |
| **Why was it built this way?** | `docs/adr/decisions-log.md` — every decision with reason and author |

### 1.3. Seven Properties & Their Mechanisms
| # | Property | Mechanism | Location |
| :---: | :--- | :--- | :--- |
| 1 | Picks its own task | Plan with `[ ]`/`[x]`, dependencies, and order | `tasks.md`, `task-delivery` workflow |
| 2 | Finds requirements & decisions | Cross-cutting IDs, links in task rows, source-of-truth hierarchy | Specification, `decisions-log.md`, `AGENTS.md` |
| 3 | Test before code | Task execution skill, "Done when" criteria | `implement-task`, `tasks.md` |
| 4 | Never commits red | Unified check command, commit hooks | `make check`, `pre-commit` |
| 5 | Logs decisions | Decisions log, ADR creation skill | `decisions-log.md`, `create-adr` |
| 6 | Independent review & stop | Roles with separated permissions, checkpoint workflow, human gate | `agents/roles/`, `checkpoint.yaml` |
| 7 | Resumes without memory | Reports with "Resume State," resume prompt, verified fact memory | `agents/reports/`, `resume.md`, `agents/memory/` |

### 1.4. Separation of Responsibilities
| Role | Decides | Does Not Decide |
| :--- | :--- | :--- |
| **Owner (Human)** | Money, user-facing copy, PII, Constitution, merging to `main`, production actions | How code is structured |
| **Architect (Agent)** | Architectural trade-offs, decision logs, step plans | Code, Owner questions |
| **Implementer (Agent)** | Implementing a single task via TDD | Changing requirements |
| **Tester (Agent)** | Negative and edge-case scenarios from specs | Editing application code |
| **Reviewer (Agent)** | Verdict: `APPROVE` / `REWORK` | Edits nothing (read-only) |
| **Docs-Keeper (Agent)** | Syncing documentation with code | Code |

### 1.5. End-to-End Delivery Cycle
```text
Owner: Epic → Specification → Approved tasks.md
  │
  ▼  task-delivery (per task)
pick → analyze → [architect] → implement (TDD) → verify (red ≤ 3 retries) → commit "Tx.y: ...", [x]
  │                                                   │
  │                                              escalation
  ▼  CHECKPOINT row
checkpoint: checks → tester → reviewer ──[REWORK]──▶ implementer
                                │
                            [APPROVE]
                                ▼
  docs-keeper → AGENT-RUN report → tag → STOP (human gate)
                                │
                                ▼
  Owner answers questions → answers become ADRs
```

---

## Part 2. System Anatomy

### 2.1. Repository Layers
The repository is organized by **type of knowledge**, not by technology:
* **Entry Points (root):** `README.md`, `AGENTS.md`, `CLAUDE.md`, settings, commands.
* **Stable Knowledge (`docs/`):** Constitution, domain, architecture, contracts, data, security, operations, quality, ADRs, runbooks, templates.
* **Intentions (`specs/`):** Epics, features, task plans, minor changes, archive.
* **Agent Layer (`agents/`):** Roles, policies, skills, workflows, prompts, memory, reports.
* **Code (`src/`, `migrations/`, `config/`, `scripts/`):** Implementation.
* **Verification (`tests/`, `infrastructure/ci/`):** All test levels, golden benchmarks, hooks.
* **Generated (`reports/generated/`, caches):** Not part of agent context.

### 2.2. Entry Points: `README.md`, `AGENTS.md`, `CLAUDE.md`
* **`README.md`** — for humans.
* **`AGENTS.md`** — tool-agnostic contract (a few KB) for any AI agent: project summary, source-of-truth priority, mandatory task order, prohibitions, and commands.
* **`CLAUDE.md`** — thin tool adapter starting with `@AGENTS.md`, adding only Claude Code specifics (roles, skills, context limits, git rules).

### 2.3. Hierarchy of Sources of Truth
1. `docs/constitution.md` — immutable principles.
2. `docs/domain/rules.md` ("Mandatory Decisions" `D-*`) — Owner overrides over raw sources.
3. `specs/features/FEAT-*/specification.md` — current feature requirements.
4. `docs/architecture/`, `api/`, `data/`, `security/`, `operations/`, `quality/`.
5. `docs/adr/decisions-log.md` — why decisions were made.
6. `tests/test-data/golden/` — immutable core logic benchmarks.

Raw client sources (`docs/*/sources/`, `docs/domain/reference/`) are strictly read-only.

### 2.4. The Constitution (`docs/constitution.md`)
5–10 short, immutable principles editable only by the Owner (technically blocked for agents). **Every principle must be backed by a test or a review axis** (e.g., determinism, Owner-owned copy, human approval for irreversible actions, verified payment events, channel-independent core, golden benchmarks, minimal/temporary PII, resource limits, idempotency, transparency).

### 2.5–2.7. Domain Rules, Specifications & IDs
* **Mandatory Decisions (`D-1...D-N`):** Resolve contradictions in raw sources before coding.
* **Specs:** `EPIC-NNN` → `FEAT-NNN/specification.md` (`R-<AREA>-N When..., the system must...`, `NFR-*`) → `tasks.md` with `[ ]`/`[x]`, `Deps:`, `Done when:`, `⚠` (incomplete), `?` (deferred), and `CHECKPOINT N`.
* **IDs:** `EPIC-N`, `FEAT-N`, `CHG-N`, `R-*`, `NFR-N`, `D-N`, `ADR-N`, `A-N`, `OQ-N`, `T<phase>.<N>`, `B-N`, `AGENT-RUN-YYYY-MMDD-NN`, `SYN-NN`.

### 2.8. Agent Layer
* **Roles (`agents/roles/*.md`):** `architect` (high-tier), `implementer` (mid-tier), `tester` (mid-tier, spec-driven), `reviewer` (high-tier, **read-only**), `docs-keeper` (light-tier). Symlinked to `.claude/agents`.
* **Policies (`agents/policies/`):** `access.md` (permissions matrix), `budgets.md` (model tiers, spend stop, ≤ 15 files per analysis, ≤ 3 fix retries, ≤ 2 hours per task, 2–3 concurrent subagents), `escalation.md` (stop triggers and single-message question format with options).
* **Skills (`agents/skills/*/SKILL.md`):** `implement-task`, `create-adr`, `acceptance-check`, `checkpoint-report`.
* **Workflows (`agents/workflows/`):** `task-delivery.yaml`, `checkpoint.yaml`.
* **Prompts (`agents/prompts/`):** `start.md`, `start-unattended.md`, `resume.md`.
* **Memory & Reports:** `agents/memory/` (verified facts only, one file per fact), `agents/reports/AGENT-RUN-...md` (created via `make report`).

### 2.9–2.16. Decisions Log, Lifecycle, Checkpoints, Git, Checks & Security
* **Decisions Log (`docs/adr/decisions-log.md`):** `ADR-N`, `A-N`, `OQ-N`. Never reuse IDs; mark superseded entries; distinguish human vs. autonomous decisions in the `who` column.
* **Checkpoint (`CHECKPOINT N`):** `make check` + `make accept` → `tester` adds negative tests → `reviewer` inspects `git diff <prev-tag>..HEAD` across 9 axes (loops until `APPROVE`) → `docs-keeper` syncs docs → `AGENT-RUN` report → git tag & human gate.
* **Unified Commands:** `setup`, `test`, `test-unit`, `test-int`, `lint`, `typecheck`, `security`, `docs-check`, `check`, `accept`, `report`. Logic lives in `scripts/tasks.py`; prints `== check: OK` or `== check: FAIL (code N)`.
* **Secrets & PII Defense-in-Depth:** Stored outside repo (`~/.config/<project>/env`, `~/<project>-data/`), `.env.example`, `.gitignore`, `.claude/settings.json` (`permissions.deny`), offline `pre-commit` hooks, and an autouse test fixture stripping real secrets.
* **Context & Cost:** 4-layer progressive disclosure, model hierarchy, and `tools/budget-guard.sh`.

### 2.17–2.19. Execution Modes & Maintenance
* **Human-Gated (`start.md`) vs. Unattended (`start-unattended.md`):** Unattended mode defers approval (logs conservative decisions as "autonomous — pending Owner review," uses stubs logged in `docs/operations/stubs.md`, stops cleanly on budget limit), while keeping production/secret prohibitions strictly intact.

---

## Part 3. Rationale: Why Each Practice Matters

Every practice addresses a specific LLM failure mode:
1. **Files over chat** — defeats zero cross-session memory.
2. **Short `AGENTS.md` + links** — prevents attention dilution on long prompts.
3. **Thin tool adapters** — avoids vendor lock-in.
4. **Explicit source-of-truth hierarchy** — resolves conflicting specs deterministically.
5. **Executable Constitution** — prevents local optimization from breaking global invariants.
6. **Testable `R-*` requirements & atomic `tasks.md`** — caps interruption cost to one task.
7. **Separated roles & read-only reviewer** — eliminates self-review blind spots.
8. **Spec-driven tester & immutable golden data** — prevents tests from validating bugs.
9. **Unified single-line-summary commands** — saves context tokens.
10. **Multi-layered secrets protection** — prevents accidental leaks into git history or logs.

---

## Part 4. Deployment Manual: Step-by-Step

* **Step 0:** Assign the Owner and their reserved decisions.
* **Step 1:** Place raw sources in `docs/*/sources/` (read-only).
* **Step 2:** Write `docs/constitution.md` (5–10 verifiable principles) and block agent edits.
* **Step 3:** Resolve domain contradictions into `D-1...D-N` + glossary.
* **Step 4:** Document system architecture, contracts, data model, security, operations, and testing strategy.
* **Step 5:** Create Epic, Feature Spec (`R-*`, `NFR-*`), and `tasks.md` with phases and `CHECKPOINT`s.
* **Step 6:** Assemble `agents/` (roles, policies, skills, workflows, prompts, symlinks).
* **Step 7:** Create root entry points and technical prohibitions.
* **Step 8 (Phase 0 — Skeleton):** `git init`, `baseline` tag, unified commands, commit hooks, risky-tech spike, green `make check`.
* **Step 9:** Anonymize golden acceptance data and add synthetic cases.
* **Step 10:** Launch from repository root (`tmux` for long runs) using `agents/prompts/start.md`.
* **Step 11:** Transition to maintenance (runbooks, closing `stubs.md`, `B-N` follow-ups, `CHG-N`).

---

## Part 5. Field Lessons & Common Mistakes

* **Key Lessons:** Always launch sessions from repo root; review configs as strictly as code; budget for 2–3 review rounds; keep `decisions-log.md` rows short; bind `xfail` to specific reasons; remember YAML workflows and `.claudeignore` are advisory, not enforceable locks.
* **Common Mistakes:** Overly long root file; rules without tests; autonomy for its own sake; reviewer with edit permissions; oversized tasks; leaving Owner decisions in chat; weakening tests; storing secrets inside the working directory.

---

## Part 6. Checklists

* **Pre-Launch:** Owner assigned; sources read-only; Constitution + checks; `D-*` resolved; docs & specs approved; agent layer & root files ready; secrets outside repo; golden data anonymized.
* **Pre-Task:** Dependencies closed; `R-*`/`D-*`/`ADR-*` located; no Owner fork; plan ready.
* **Pre-Commit:** Tests written first and failed; `make check` green; no weakened tests or edited golden data; `[x]` marked; ADR logged; commit starts with task ID.
* **At Checkpoint:** Checks/accept/spend logged; `tester` added negative cases; `reviewer` approved all axes; `docs-keeper` synced; `AGENT-RUN` report written; tag set, awaiting human merge.
* **Pre-Production:** `stubs.md` cleared/approved; all "unverified on real integration" items tested; open questions closed; runbooks ready; E2E smoke test passed.

---

## Glossary

| Term | Definition |
| :--- | :--- |
| **Agent / Subagent** | An AI model with tool access; a subagent is a specialized role with its own prompt, model, and tool limits |
| **Skill / Workflow** | Step-by-step procedure (`SKILL.md`) / multi-step process definition (`.yaml`) |
| **AGENTS.md / CLAUDE.md** | Universal agent rules file / tool-specific adapter importing `@AGENTS.md` |
| **Constitution** | Short list of immutable project principles backed by automated checks |
| **ADR / A-* / OQ-*** | Architecture Decision Record / Assumption / Open Question for the Owner |
| **Golden / Synthetic** | Immutable client acceptance benchmarks / hand-derived test cases for uncovered scenarios |
| **CHECKPOINT / Human Gate** | Phase-end stop for independent review, reporting, and human approval |
| **Idempotency / Determinism** | Repeated operations produce no duplicates / identical inputs always yield identical outputs |
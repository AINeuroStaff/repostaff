# RepoStaff

**Your virtual engineering department living inside Git.**
*Layered Operating Environment for Autonomous Agentic SDLC (L3.5 → L5).*

🌐 **English** | [🇷🇺 Русская версия](README.ru.md)

[![Autonomy Level](<https://img.shields.io/badge/Autonomy-L3.5%20Ready%20%7C%20L4--L5%20Roadmap-0f4c81>)](ROADMAP.md)
[![Agents](<https://img.shields.io/badge/Agents-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-065f46>)](#tool-compatibility)
[![Methodology](<https://img.shields.io/badge/Core-Spec--Driven%20%2B%20TDD-d97706>)](#how-it-works)
[![License](https://img.shields.io/badge/Attribution-Required-64748b)](#author--license)

> **“I don’t write code: AI agents run development inside my repository.”**

**RepoStaff** is a practical operating environment and methodology for #**AIProductBuilder** — specialists at the intersection of business, architecture, and product development who turn complex business problems into production-ready software by orchestrating a virtual engineering department directly inside Git.

Instead of treating AI as an "IDE with a chat," RepoStaff structures the repository as a strict, verifiable operating environment where agents pick tasks, follow architectural rules, write tests first, review each other's work with separated permissions, and resume seamlessly across session boundaries.

---

## Modular Architecture (`L3.5 → L5`)

RepoStaff is designed to grow without breaking your repository contracts. As your team's AI SDLC maturity evolves, you add layers on top of the same Git foundation:

| Package / Layer              |    Maturity    |           Status           | Scope                                                                                                                                                                                  |
| :--------------------------- | :------------: | :------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`repostaff-core`** | **L3.5** | **Ready (`v1.0`)** | Repository OS inside Git: knowledge layers, `AGENTS.md`, 5 roles with strict permissions, executable Constitution, SDD, `decisions-log.md`, TDD, `make check`, `CHECKPOINT`    |
| **`repostaff-ci`**   |  **L4**  |     Planned (`v2.0`)     | 24/7 Server Orchestration: deterministic CI/CD state machine (GitHub Actions / GitLab CI), isolated sandboxes, hardware kill-switches, cross-model review, tracing & harness `evals` |
| **`repostaff-auto`** |  **L5**  |     Vision (`v3.0`)     | Managed Autonomy: dynamic `blast radius` risk router, ephemeral preview environments, canary auto-releases, and dual feedback loops (session mining + production SRE monitoring)     |

---

## Your Virtual Engineering Department

RepoStaff eliminates LLM self-deception by enforcing strict separation of duties and tool permissions:

### Active Staff (`repostaff-core` — L3.5)

| Role                                 |    Executor    | Decides / Owns                                                                      | Strictly Forbidden                        |
| :----------------------------------- | :-------------: | :---------------------------------------------------------------------------------- | :---------------------------------------- |
| **Owner / AI Product Builder** |      Human      | Money, user-facing copy, PII, Constitution, merging to `main`, production actions | Writing application code                  |
| **`architect`**              | AI (High-tier) | System trade-offs, resolving source conflicts (`D-*`), ADRs, step-by-step plans   | Writing code, making Owner decisions      |
| **`implementer`**            |  AI (Mid-tier)  | Implementing one task at a time via TDD, updating `tasks.md`                      | Changing requirements, weakening tests    |
| **`tester`**                 |  AI (Mid-tier)  | Negative and edge-case tests derived from specs (not from code)                     | Modifying application code                |
| **`reviewer`**               | AI (High-tier) | Independent verdict (`APPROVE` / `REWORK`) against specs & Constitution         | **Read-only** (no write/edit tools) |
| **`docs-keeper`**            | AI (Light-tier) | Syncing contracts, `README`, links, and `[x]` status with code                  | Modifying application code                |

### Upcoming Staff (`repostaff-auto` — L5)

* **Risk Officer (Blast Radius Classifier):** Evaluates task dependencies, data-loss risk, and reversibility to route tasks into autonomous, semi-autonomous, or human-gated pipelines.
* **SRE / Feedback Agent:** Monitors production logs, errors, and SLOs to automatically file bug-fix tasks or propose updates to harness rules.

---

## How It Works

### Three Questions the Repository Always Answers

Because agents have no memory between sessions, every critical fact lives in a single canonical location:

1. **What to do right now?** → `specs/features/FEAT-NNN-.../tasks.md` (first open task with satisfied dependencies).
2. **By what rules?** → `AGENTS.md` → `docs/constitution.md` → `agents/policies/` → task `SKILL.md`.
3. **Why was it built this way?** → `docs/adr/decisions-log.md` (`ADR-*`, assumptions `A-*`, open questions `OQ-*`).

### Hierarchy of Sources of Truth

When requirements conflict, agents follow a strict priority order:

1. `docs/constitution.md` — immutable principles (each backed by a test or review axis; editing is technically blocked).
2. `docs/domain/rules.md` — Owner's mandatory domain decisions (`D-1...D-N`) overriding raw sources.
3. `specs/features/FEAT-*/specification.md` — functional (`R-*`) and non-functional (`NFR-*`) requirements.
4. `docs/architecture/`, `api/`, `data/`, `security/`, `operations/`, `quality/`.
5. `docs/adr/decisions-log.md` — decision history with explicit authorship (`who`).
6. `tests/test-data/golden/` — immutable acceptance benchmarks.

### Core Delivery Loop (`repostaff-core`)

```text
Owner: Epic → Specification → Approved tasks.md
     │
     ▼  task-delivery (per task)
pick → analyze → [architect] → implement (TDD) → verify (make check, ≤ 3 retries) → commit [x]
     │
     ▼  CHECKPOINT N
checks → tester → reviewer (read-only) ──[REWORK]──▶ implementer
     │
     ▼  [APPROVE]
docs-keeper → AGENT-RUN report → git tag → STOP (human gate)
```

---

## Battle-Tested in Production

The methodology was validated on a real-world service built by AI agents from an empty directory to launch readiness:

* **Timeline:** Several working days from scratch to launch-ready service.
* **Scale:** 7 phases, ~70 atomic commits, ~70 logged decisions (`ADR`), and **1,000+ automated tests**.
* **Resilience:** Operated in both human-gated and unattended modes; when sessions hit token/spend limits, subsequent sessions resumed cleanly from `AGENT-RUN` reports and `resume.md` with zero context loss.

---

## Quick Start

### Option A: New Project (Greenfield)

1. Copy the template from `packages/core/template/` into your new repository.
2. Place raw business materials into `docs/*/sources/` (read-only) and define 5–10 principles in `docs/constitution.md`.
3. Run `make check` to verify the baseline environment.
4. Launch your AI agent from the repository root using `agents/prompts/start.md`.

### Option B: Existing Project (Brownfield)

1. Open your existing repository with Claude Code, Codex, or Cursor.
2. Feed the bootstrap prompt from `packages/core/bootstrap-prompt.md` (Appendix 3).
3. The agent will inspect your codebase and scaffold the missing RepoStaff layers without breaking existing code.

### Tool Compatibility

Everything that makes RepoStaff reliable lives in Git and deterministic checks (`make check`), not in vendor lock-in:

* **Claude Code:** Uses `CLAUDE.md` (importing `@AGENTS.md`), symlinks `.claude/agents` & `.claude/skills`, and `permissions.deny`.
* **Codex / Cursor / Other Agents:** Read `AGENTS.md` directly; roles are invoked via separate sessions reading `agents/roles/*.md`; `pre-commit` hooks and `make check` enforce guardrails universally.

---

## Repository Structure

```text
repostaff/
├── README.md                    # Main showcase (EN)
├── README.ru.md                 # Main showcase (RU)
├── ROADMAP.md                   # Public roadmap (L3.5 → L4 → L5)
├── LICENSE                      # Usage & attribution terms
├── docs/
│   ├── methodology/             # Full handbook (PDF & Markdown)
│   ├── concepts/                # AI Product Builder, Blast Radius, SDD, Evals
│   └── case-studies/            # Real-world build breakdown (7 phases, 1000+ tests)
├── packages/
│   ├── core/                    # [L3.5 — Ready] Repo template, adapters, bootstrap prompt
│   ├── ci/                      # [L4 — Planned] CI/CD state machine, kill-switches, evals
│   └── auto/                    # [L5 — Vision] Blast Radius Engine, preview stands, SRE loops
└── examples/                    # Minimal demo service built with RepoStaff
```

---

## Author & License

* **Author:** Vladimir Dubinin — AI Product Builder & creator of the RepoStaff methodology.
* **Telegram:** [@AI_NeuroStaff](https://t.me/AI_NeuroStaff)
* **Contact:** `SmallTiger@mail.ru`
* **License:** Attribution to the author is required when using or adapting this methodology (© Vladimir Dubinin, November 2026). See [LICENSE](LICENSE) for details.

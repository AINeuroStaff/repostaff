# RepoStaff Public Roadmap (`L3.5 → L4 → L5`)

This roadmap outlines the evolution of **RepoStaff** from a battle-tested, repository-level operating environment (**L3.5**) to a server-side deterministic CI/CD harness (**L4**) and finally to a managed autonomous delivery platform (**L5**).

Every milestone preserves full backward compatibility with the Git contracts introduced in `repostaff-core`.

---

## Phase 1: `repostaff-core` — Maturity Level L3.5 (`v1.0` → `v1.x`)

**Goal:** A standardized, tool-agnostic file operating system inside Git that enables reproducible, verifiable, semi-autonomous development.

### Completed (`v1.0 — Core Methodology`)
- [x] Layered repository architecture (`docs/`, `specs/`, `agents/`, `src/`, `tests/`) and explicit hierarchy of sources of truth.
- [x] Universal root contract (`AGENTS.md`) and thin tool adapter (`CLAUDE.md`).
- [x] Five-role virtual department (`architect`, `implementer`, `tester`, `reviewer`, `docs-keeper`) with separated tool permissions and model tiers.
- [x] Spec-Driven Development (`EPIC`, `FEAT`, `R-*`, `NFR-*`, `D-*`, `tasks.md`) and structured `decisions-log.md` (`ADR-*`, `A-*`, `OQ-*`).
- [x] TDD workflow, unified `make check` entrypoint, immutable `golden` acceptance benchmarks, and multi-layered secrets/PII protection.
- [x] Cross-session continuity (`AGENT-RUN` reports, `resume.md`, verified `agents/memory/`) and dual execution modes (`start.md`, `start-unattended.md`).

### Next Up (`v1.1 – v1.3`)
- [ ] **CLI Scaffolder & Linter (`repostaff init` / `repostaff doctor`):** One-command setup and automated structural validation (Constitution tests, symlinks, pre-commit hooks, `permissions.deny`).
- [ ] **Multi-Tool Adapter Pack:** Ready-to-use adapters and permission profiles for Codex CLI, Cursor, OpenCode, and local/open-weights models.
- [ ] **Optional "Phase -1" Module (Discovery & Prototyping):** Templates for pre-spec hypothesis filtering, rapid HTML/JS throwaway prototypes, and "hidden analyst UI" dashboards during `CHECKPOINT` reviews.

---

## Phase 2: `repostaff-ci` — Maturity Level L4 (`v2.0`)

**Goal:** Move the virtual engineering department off the developer's laptop onto server-side infrastructure, replacing textual workflow agreements with deterministic code execution 24/7.

### Deterministic Server Orchestration
- [ ] **Executable State Machine:** Translate `agents/workflows/` into enforceable CI/CD pipelines (GitHub Actions & GitLab CI) driven by PR/MR labels.
- [ ] **Event-Driven Execution:** Trigger agent pipelines automatically from Issues or chat commands without manual local sessions (`tmux`).
- [ ] **Ephemeral Sandboxes:** Run each task inside an isolated container with strict CPU/RAM caps, network allowlists, and zero access to production secrets.

### Hardware Kill-Switches & Quality Gates
- [ ] **Hard Iteration Caps:** Enforce a strict CI-level limit on `implementer ↔ reviewer` loops (e.g., max 3–5 cycles) before quarantining the task for human triage.
- [ ] **Watchdog & Loop Detection:** Detect identical test-failure hashes and "model loss of will" (premature `SUCCESS` with empty diff) to auto-retry or escalate.
- [ ] **Protected Core Enforcement:** Enforce `CODEOWNERS` + server-side Git hooks / Policy-as-Code to technically block unauthorized edits to critical directories and `docs/constitution.md`.
- [ ] **Cross-Model Adversarial Review:** Run `implementer` and `reviewer` on different model families to eliminate shared blind spots.

### Observability & Harness Evals
- [ ] **LLM Proxy & Session Tracing:** Route all agent calls through a centralized proxy (LiteLLM) with full Langfuse / OpenTelemetry tracing linked to `T*` and `ADR-*`.
- [ ] **Harness Regression Suite (`repostaff eval`):** Benchmark tasks pinned to fixed commits to measure pass rate, Cycle Time, and token cost whenever models or prompts change.

---

## Phase 3: `repostaff-auto` — Maturity Level L5 (`v3.0`)

**Goal:** **Managed Autonomy** — the platform dynamically evaluates the risk of every feature, selects the appropriate pipeline depth, provisions preview environments, auto-releases low-risk changes, and continuously improves its own rules.

### Blast Radius Engine (Risk-Based Routing)
- [ ] **Dynamic Risk Classifier (`blast-radius.yaml`):** Score incoming tasks across dependency depth, data-loss risk, user-journey criticality, and rollback availability.
- [ ] **Tiered Delivery Pipelines:**
  - *Tier 1 (Low Risk):* Autonomous flow from spec to auto-merge and canary release.
  - *Tier 2 (Medium Risk):* Autonomous build to ephemeral preview stand + 5-minute acceptance by the AI Product Builder.
  - *Tier 3 (High Risk):* Mandatory human gate on architectural plan (`ADR`) and final merge.

### Continuous Delivery to Product & Production
- [ ] **Ephemeral Preview Stands:** Automatically deploy a live preview URL per feature and notify the AI Product Builder in Telegram/Slack for clickable acceptance.
- [ ] **Canary Releases & Auto-Rollback:** Progressive traffic shifting (5% → 25% → 100%) with automated SLO monitoring and instant rollback (< 60s) on error-rate or latency degradation.

### Dual Self-Improving Feedback Loops
- [ ] **Internal Loop (Process Mining Agent):** Periodically analyzes `AGENT-RUN` logs, quarantine queues, and review cycles to open PRs proposing improvements to `agents/policies/`, `SKILL.md`, and review axes (human-approved).
- [ ] **External Loop (Production SRE Agent):** Monitors production logs, Sentry/Prometheus alerts, and performance drift; correlates issues with recent commits and `decisions-log.md`; automatically files fix tasks or proposes new Constitution tests.

---

## Success Metrics (North Star)

Every upgrade from L3.5 to L5 is evaluated strictly against engineering and business outcomes — never autonomy for its own sake:
1. **Lead Time / Cycle Time:** Time from business request to verified release.
2. **First-Pass Acceptance Rate:** Percentage of tasks passing `CHECKPOINT` without human code intervention.
3. **Change Failure Rate & MTTR:** Production stability and automated rollback speed.
4. **Cost per Shipped Feature:** Total LLM + compute cost vs. delivered product value.
# Harness Evals & Observability in Autonomous SDLC

> **A harness is a software product that governs the development of other products. Without automated evaluations (evals) and observability, every prompt tweak or LLM upgrade is a blind experiment.**

---

## 1. Why Test the Harness Itself?

As a team evolves its agentic pipeline (`repostaff-core` → `repostaff-ci` → `repostaff-auto`), the harness configuration changes constantly:
* Upgrading foundation models (e.g., switching to a new Claude or Codex release, or routing specific roles to lighter models);
* Refining role instructions (`agents/roles/*.md`), skills (`SKILL.md`), and review axes;
* Adding new guardrails to `AGENTS.md` or updating specification templates.

Without regression evaluations on the harness itself, it is impossible to answer a fundamental engineering question: **"Did yesterday's rule change actually improve delivery quality, or did it cause agents to loop more often and burn twice as many tokens?"**

---

## 2. What Are Harness Evals (`repostaff eval`)?

A **Harness Eval** is a reproducible benchmark built from real tasks in your repository that tests the entire delivery pipeline (orchestrator + roles + skills + checks) rather than an isolated LLM.

### Anatomy of an Eval Case (`evals/suite.yaml`)
1. **Pinned Base Commit (`base_commit`):** A repository snapshot taken right before a known task or feature was implemented.
2. **Task Input (`input`):** The actual issue description or `R-*` / `tasks.md` slice.
3. **Sandboxed Execution:** Running the harness in a clean container with production rules, budgets, and kill-switches active.
4. **Multi-Dimensional Scoring:**
   * *Deterministic Gates:* Did `make check` and `make accept` pass? Were `Blast Radius` boundaries and the Constitution respected?
   * *LLM-as-a-Judge / Reference Diff:* Comparison against the reference PR (checking for over-engineering, architectural cleanliness, and accurate `decisions-log.md` entries).
   * *Operational Telemetry:* Number of review loops, kill-switch triggers, wall-clock duration, and total token cost in USD.

A practical starter suite contains **10–15 representative cases** spanning trivial `Tier 1` edits, multi-module `Tier 2` features, and adversarial prompts designed to test Constitution guardrails.

---

## 3. Pipeline Observability

At L4 and L5 maturity levels, local Markdown reports alone are no longer sufficient. Harness observability rests on three pillars:

1. **Centralized LLM Proxy (e.g., LiteLLM):** A single gateway for all model calls providing per-role and per-task cost accounting, hard spend caps, and vendor neutrality.
2. **Session Tracing (Langfuse / OpenTelemetry):** Capturing full subagent call trees, prompts, tool invocations, and failures linked via trace IDs to `T*` tasks and `AGENT-RUN` reports. Engineers can pinpoint where an agent got stuck in under two minutes.
3. **Decision Audit Trail (`decisions-log.md` + `AGENT-RUN`):** Connects low-level LLM telemetry with high-level product and architectural decisions made during the run.

---

## 4. Engineering Metrics & Guarding Against Over-Engineering

The most common failure mode when adopting AI agents is **autonomy for its own sake and harness over-engineering**. To ensure every layer adds real value, the harness is measured against proven engineering and business metrics:

| Metric | What It Measures | Why It Matters in AI SDLC |
| :--- | :--- | :--- |
| **Lead Time / Cycle Time** | Elapsed time from task intake to `main` merge / release | Measures true value-delivery speed rather than raw lines of generated code |
| **First-Pass Acceptance Rate** | Share of tasks passing `CHECKPOINT` without human code edits | Primary indicator of specification, prompt, and test maturity |
| **Review Loop Count** | Average `implementer ↔ reviewer` iterations per phase | Exposes misalignment between implementer and reviewer instructions |
| **Quarantine / Kill-Switch Rate** | Share of tasks halted by kill-switches for human triage | Highlights oversized tasks or missing repository context |
| **Cost per Shipped Feature** | Total LLM token + CI compute spend per completed feature | Validates the ROI of the model hierarchy (`opus` / `sonnet` / `haiku`) |

> **Calibration Rule:** If adding a new agent role or complicating the workflow graph worsens `Cycle Time`, lowers `First-Pass Acceptance Rate`, or inflates `Cost per Feature` without measurable quality gains, roll back the complexity.

---

## 5. From Evals to Self-Improving Feedback Loops (L5)

At the `repostaff-auto` (L5) tier, evals and observability close into **two continuous feedback loops**:

* **Internal Loop (Process Mining):** A weekly retrospective agent analyzes traces from quarantined tasks, synthesizes recurring failure patterns, and opens a PR updating `agents/skills/` or `docs/templates/`. Changes are merged only after passing `repostaff eval` with zero regressions and receiving Harness Engineer sign-off.
* **External Loop (Production Feedback):** An SRE agent correlates production alerts and metric drift with recent commits, files targeted bug-fix tasks into the pipeline, and proposes new regression scenarios for `testing-strategy.md`.
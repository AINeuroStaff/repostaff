# Blast Radius & Risk Management in Autonomous SDLC

> **Managed autonomy (L5) differs from "blind autopilot" because the depth of human control dynamically scales with the cost of failure.**

---

## 1. What Is Blast Radius?

**Blast Radius** is a formalized assessment of the potential damage a specific system change could cause if it turns out to be flawed.

Without blast radius classification, teams fall into one of two traps:
1. **Control Paralysis (L3):** Humans manually review and approve every trivial change—from fixing a typo in a config file to adding a unit test. Speed gains are erased by manual dispatching.
2. **Uncontrolled Risk (False L5):** Agents are allowed to auto-merge and auto-deploy any change, including database migrations and payment logic, inevitably leading to severe production incidents.

**Solution:** Sort incoming tasks into **risk buckets** and automatically route them into delivery pipelines with appropriate autonomy and verification depth.

---

## 2. Blast Radius Evaluation Criteria

Every task is scored across four engineering and product dimensions:

1. **Dependency Depth & Criticality:** How many modules, services, and external contracts depend on the modified component (an isolated helper vs. the core domain engine `src/core/`).
2. **Data Loss or Corruption Risk:** Whether the change touches database schemas (`migrations/`), financial balances, PII, or irreversible state transitions.
3. **User Journey Criticality:** Whether the affected path sits on the primary monetization/onboarding flow or a secondary internal report.
4. **Reversibility & Observability (Blast Containment):** Whether the change can be rolled out via canary (e.g., 5% traffic), monitored via instant degradation metrics, and automatically rolled back within seconds.

---

## 3. Risk-Based Routing Matrix

In `RepoStaff` (`repostaff-core` → `repostaff-auto`), tasks are routed across three risk tiers:

| Risk Tier | Typical Tasks | Pipeline Route | Merge & Release Condition |
| :--- | :--- | :--- | :--- |
| **Tier 1: Low Risk**<br>*(Green Zone)* | Reference copy updates, documentation, unit/synthetic tests, local refactoring without contract changes | `implementer` → `make check` → `reviewer` (1 pass) → `docs-keeper` | **Full Autonomy:** Auto-merge to `main` and canary release upon green checks and `APPROVE` verdict |
| **Tier 2: Medium Risk**<br>*(Yellow Zone)* | New product feature in `src/app/`, new API endpoint, external integration following an approved contract | `architect` (plan) → `implementer` → `tester` → `reviewer` (cross-model) → Preview Stand | **Semi-Autonomy:** Automatic ephemeral stand deployment + acceptance by AI Product Builder without reading code |
| **Tier 3: High Risk**<br>*(Red Zone)* | Billing/payment core, authentication, PII handling, DB migrations, edits to `docs/constitution.md` or CI policies | `architect` (ADR + plan) → **STOP (human plan approval)** → `implementer` → Security Gate → Dual Review | **Strict Control:** Dual sign-off (Owner + Engineer), manual release via runbook |

---

## 4. Dual Protection Loop: Pre-Flight & Quality Gate

Blast radius enforcement runs twice—both before and after code generation:

* **Pre-Flight Classification (before agent launch):** The classifier evaluates the task, generates an allowlist of permitted file paths (`allowed_paths`), and assigns the pipeline tier.
* **Post-Flight Verification at the Quality Gate (after agent commit):** A deterministic script inspects the actual `git diff --name-only`. If a task was classified as `Tier 1 (Low Risk)` but the agent modified a file inside `migrations/` or `src/core/billing/`, the gate immediately aborts the pipeline (`EXIT_BLAST_RADIUS_EXCEEDED`) and quarantines the branch for human triage.
* **Frozen Core Zones:** Critical files (`docs/constitution.md`, raw client sources `docs/*/sources/`, `golden/` benchmarks, secrets) are locked via technical write-denials (`permissions.deny`, `CODEOWNERS`, and server-side Git hooks).

---

## 5. Iterative Autonomy Expansion

Blast radius thresholds are calibrated empirically over time:
1. Initially, only trivial, completely reversible tasks enter the fully autonomous bucket (`Tier 1`).
2. The team tracks `CHECKPOINT` pass rates and production stability metrics.
3. As test coverage, harness evals, and observability mature, subsets of `Tier 2` tasks graduate into `Tier 1`, safely expanding the autonomous zone without spiking operational risk.
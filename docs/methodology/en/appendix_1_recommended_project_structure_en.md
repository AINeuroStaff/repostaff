# Appendix 1. Recommended Project Structure

*Companion to "Agentic Software Development: Project Organization Methodology"*

> © Vladimir Dubinin, November 2026. Attribution is required when using this methodology.

---

## A1.1. Full Directory Tree

```text
<project>/
├── README.md                        # for humans: what it is, structure, how to run
├── AGENTS.md                        # universal rules for any AI agent (concise)
├── CLAUDE.md                        # Claude Code adapter: @AGENTS.md + tool specifics
├── Makefile                         # thin wrapper over scripts/tasks.py
├── .gitignore                       # excluded from git and backups
├── .claudeignore                    # excluded from agent context (advisory)
├── .env.example                     # environment variable names without values
├── pyproject.toml | package.json | go.mod  # project manifest & tool configs
├── .claude/
│   ├── settings.json                # technical prohibitions (permissions.deny)
│   ├── agents -> ../agents/roles    # symlink: roles exposed as subagents
│   └── skills -> ../agents/skills   # symlink: skills exposed to tool
├── docs/                            # STABLE KNOWLEDGE
│   ├── constitution.md              # immutable principles
│   ├── product/
│   │   ├── business-model.md        # purpose, audience, revenue, constraints
│   │   ├── mockup/                  # UI & document mockups
│   │   └── sources/                 # raw client materials (read-only)
│   ├── domain/
│   │   ├── rules.md                 # domain rules + Mandatory Decisions (D-*)
│   │   ├── glossary.md              # domain terminology
│   │   ├── sources/                 # raw domain specs (read-only)
│   │   └── reference/               # client tables, calculators, references (read-only)
│   ├── architecture/
│   │   ├── architecture.md          # chosen design, components, stack, deployment
│   │   └── current-state.md         # (brownfield) actual current state of code
│   ├── api/contracts.md             # all external interfaces
│   ├── data/data-model.md           # state machine, tables, schemas, events
│   ├── security/security.md         # secrets, PII, input protection
│   ├── operations/
│   │   ├── operations.md            # monitoring, resources, admin requirements
│   │   └── stubs.md                 # stubs and "unverified on real integration"
│   ├── quality/testing-strategy.md  # test pyramid, golden data, critical scenarios
│   ├── adr/
│   │   ├── decisions-log.md         # log: decisions, assumptions, open questions
│   │   └── ADR-NNN-<slug>.md        # detailed records for major decisions
│   ├── runbooks/                    # operations and owner guides
│   └── templates/                   # templates: ADR, feature-spec, report, skill
├── specs/                           # INTENTIONS TO CHANGE THE SYSTEM
│   ├── epics/EPIC-NNN-<slug>.md
│   ├── features/FEAT-NNN-<slug>/
│   │   ├── specification.md         # R-*, NFR-*, acceptance criteria
│   │   └── tasks.md                 # task plan — current agent workbench
│   ├── changes/CHG-NNN-<slug>.md    # minor changes
│   └── archived/                    # completed and canceled specs
├── agents/                          # AGENT LAYER
│   ├── roles/                       # architect, implementer, tester, reviewer, docs-keeper
│   ├── policies/                    # access.md, budgets.md, escalation.md
│   ├── skills/<name>/SKILL.md       # implement-task, create-adr, acceptance-check, checkpoint-report
│   ├── workflows/                   # task-delivery.yaml, checkpoint.yaml
│   ├── prompts/                     # start.md, start-unattended.md, resume.md
│   ├── memory/                      # README.md + verified fact files
│   └── reports/                     # README.md + AGENT-RUN-... reports
├── src/                             # Code (or packages: core/, app/...)
│   ├── core/                        # pure domain logic (no network, DB, or channels)
│   └── app/                         # channels, integrations, storage, workers
├── migrations/                      # DB schema migrations (append-only)
├── config/                          # non-secret configs and user-facing copy
├── data/                            # code reference tables (no user data)
├── scripts/                         # tasks.py, checks, converters, generators
├── tools/                           # dev wrappers: mk, budget-guard.sh
├── tests/
│   ├── conftest.py                  # shared fixtures, incl. secret-stripping guard
│   ├── unit/
│   ├── integration/
│   ├── contract/
│   ├── e2e/
│   ├── fixtures/                    # synthetic cases, data factories
│   └── test-data/golden/            # anonymized golden benchmarks + format README
├── infrastructure/
│   ├── ci/                          # pre-commit, CI configs
│   ├── deploy/                      # service units, containers, manifests
│   └── observability/               # monitoring, alerts
└── reports/generated/               # generated check outputs (not agent context)
```

**Outside the repository:**
* `~/.config/<project>/env` — secrets (`chmod 600`).
* `~/<project>-data/` — user data, databases, backups.
* `<outside git>/golden-originals/` — raw golden benchmarks containing PII.

---

## A1.2. Maturity Profiles

| Element | Minimal (script, prototype) | Standard (service) | Full (money & PII product) |
| :--- | :---: | :---: | :---: |
| `README.md`, `AGENTS.md`, tool adapter | ✓ | ✓ | ✓ |
| `.gitignore`, `.env.example`, `settings.json` | ✓ | ✓ | ✓ |
| Unified commands & `make check` | ✓ | ✓ | ✓ |
| `tasks.md` & `decisions-log.md` | ✓ | ✓ | ✓ |
| Pre-commit hooks with secret scanning | ✓ | ✓ | ✓ |
| `implementer` + `reviewer` roles | Optional | ✓ | ✓ |
| Feature spec (`R-*`) & Constitution | — | ✓ | ✓ |
| Architecture, contracts, data model | — | ✓ | ✓ |
| Skills, workflows, prompts, reports, memory | — | ✓ | ✓ |
| All 5 roles & policies | — | Optional | ✓ |
| Golden benchmarks & synthetic data | — | If available | ✓ |
| Security/PII, stubs, runbooks | — | As needed | ✓ |
| Unattended mode | — | — | Owner decision |

---

## A1.3. Naming Conventions

| Artifact | Format | Example |
| :--- | :--- | :--- |
| Epic, feature, change | `EPIC-NNN-<slug>`, `FEAT-NNN-<slug>`, `CHG-NNN-<slug>` | `FEAT-002-export-v2` |
| Detailed ADR | `ADR-NNN-<slug>.md` | `ADR-014-queue-in-db.md` |
| Run report | `AGENT-RUN-YYYY-MMDD-NN.md` | `AGENT-RUN-2026-0312-01.md` |
| Memory fact | `YYYY-MM-DD-<slug>.md` | `2026-03-12-session-cwd-roles.md` |
| Phase branch | `feature/FEAT-NNN-phase-N` | `feature/FEAT-001-phase-2` |
| Bootstrap branch | `chore/agentic-structure` | `chore/agentic-structure` |
| Tags | `feat-NNN-baseline`, `feat-NNN-checkpoint-N` | `feat-001-checkpoint-2` |
| Commit message | `<ID>: <what was done>` | `T2.3: metrics calculation per D-1` |
| Migration | `NNN_<slug>.sql` | `004_health.sql` |

---

## A1.4. Monorepo Variant
Place shared `AGENTS.md`, `CLAUDE.md`, `docs/` (Constitution, system architecture, security), `agents/`, and `specs/` at the monorepo root. Each service under `services/<service-a>/` maintains its own concise `AGENTS.md` (stack, commands, boundaries), `docs/` (contracts, data model), `specs/`, `src/`, `tests/`, and `Makefile`. Local rules refine root rules without contradicting the Constitution.
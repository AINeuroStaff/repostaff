# Appendix 3. System Bootstrap Prompt

*Companion to "Agentic Software Development: Project Organization Methodology"*

> © Vladimir Dubinin, November 2026. Attribution is required when using this methodology.

## A3.1. How to Use
1. Place this handbook near or inside your repository (e.g., `docs/architecture/agentic-development-manual.md`).
2. Launch your AI agent from the repository root: `cd <project-path> && claude` (or `codex`).
3. Fill in the three parameters at the top of the prompt and paste it in full.
4. The agent will execute the stages, commit atomically on a dedicated branch (`chore/agentic-structure`), and stop with a report and questions.
5. Answer the questions in a single message and restart the session from the repository root so the new roles and skills register.

---

## A3.2. Prompt Text

```text
BOOTSTRAPPING AN AGENTIC DEVELOPMENT SYSTEM IN THIS PROJECT

Parameters (filled by human):
- MANUAL: <path to manual file or "none">
- MODE: "approve-plan" — show the gap analysis plan after discovery and wait for confirmation;
        "execute" — perform all safe steps immediately, stopping only on Owner questions.
- OWNER & RESERVED DECISIONS: <who is the Owner; default: money, user-facing copy, PII,
  Constitution, merging to main, production actions>

GOAL
You are operating in the repository root. Inspect the project and extend its structure so it
satisfies all seven properties of an agentic development system:
1. finds the next task on its own;
2. locates relevant requirements and past decisions;
3. writes tests before code;
4. runs checks and never commits red builds;
5. logs new decisions with rationale;
6. hands off to an independent reviewer at checkpoints and stops for human approval;
7. leaves everything needed for the next session to resume without chat memory.

Use Appendices 1 and 2 of MANUAL for structure and templates.

HARD CONSTRAINTS
- Do not delete, rename, or move existing files or code. Propose moves in the report only.
- Do not overwrite existing files (README, AGENTS.md, CLAUDE.md, .gitignore, Makefile, CI configs). Append/merge while preserving content.
- Do not change code behavior: even obvious bugs must be logged as B-N tasks, not fixed.
- Never read secrets (.env, keys, ~/.ssh, DB dumps, PII). If found, report path and type only.
- Never open binary files (xlsx, docx, pdf, DBs) with the Read tool.
- Never install global/system packages, push, deploy, or touch production systems.
- Never invent requirements: log unknowns as OQ-N or assumptions A-N ("inferred from code, verify").
- Read no more than 40 full files during discovery.

GIT
- If no repo exists: git init, branch main, commit "T0.0: initial state", tag agentic-before.
- If repo exists: verify clean working tree; create branch chore/agentic-structure and tag agentic-before.
- Keep commits small, one per stage: "T0.1: ...", "T0.2: ...".

STAGE 1. DISCOVERY (Read-Only)
Inventory: purpose, stack, code structure, commands, tests, docs, existing agent rules,
secrets/data, generated artifacts, git history, TODOs/stubs, and risks.
Determine the project profile per Appendix 1 (Minimal, Standard, or Full) with rationale.

STAGE 2. PLAN (Gap Analysis)
Produce a table: "System Element | Present / Partial / Missing | Action | Risk", plus OQs and
proposed file moves. If MODE = "approve-plan", stop and wait for confirmation.

STAGE 3. SKELETON (Commit: "T0.1: agentic development structure")
Create missing directories and files per profile (root, docs/, specs/, agents/, .claude/ symlinks).
Adapt templates to the real stack; replace all <...> with real values or "AWAITING OWNER (OQ-N)".

STAGE 4. KNOWLEDGE FROM CODE (Commit: "T0.2: documentation of actual codebase state")
Populate docs/ (architecture, contracts, data-model, security, operations, glossary) strictly from
code evidence, tagged "inferred from code <date>".

STAGE 5. RULES (Commit: "T0.3: constitution draft and policies")
Draft docs/constitution.md (5–10 verifiable principles), domain/rules.md (if applicable), and
agents/policies/. As the final action of this stage, add constitution.md edit-deny to settings.json.

STAGE 6. CHECKS (Commit: "T0.4: unified commands, checks, and hooks")
Set up unified commands (scripts/tasks.py, Makefile, tools/mk), check_secrets.py, docs_check.py,
agent_report.py, pre-commit hooks, and secret-stripping test fixture. Run make check; do not fix
pre-existing failures — record them as baseline and B-N tasks. Scan last 50 commits for secrets.

STAGE 7. WORK PLAN (Commit: "T0.5: epic, work plan, and follow-ups")
Create EPIC-001 and FEAT-001 (or FEAT-000-maintenance with CHECKPOINT 0 and B-N items).

STAGE 8. DECISIONS LOG (Commit: "T0.6: decisions log")
Record ADR-1, autonomous decisions ("autonomous — pending Owner review"), A-N, and OQ-N in
docs/adr/decisions-log.md.

STAGE 9. SELF-CHECK
Verify the 7-properties table, AGENTS.md readability (≤ 6 KB), make docs-check, zero raw <...>,
clean git status, and git check-ignore.

STAGE 10. REPORT & STOP (Commit: "T0.7: bootstrap report", tag agentic-baseline)
Write agents/reports/AGENT-RUN-<YYYY-MMDD>-bootstrap.md. Do not merge the branch.
Report concisely: what was done, top risks, numbered questions with options, reminder to restart
the session from repo root, and next prompts (start.md / resume.md). Stop.
```

---

## A3.3. Post-Run Steps & Re-Runs
1. Read `AGENT-RUN-...-bootstrap.md` and answer all questions in one message.
2. Approve or edit `docs/constitution.md` (remove the `DRAFT` tag).
3. Approve merging `chore/agentic-structure` and restart the agent from the repository root.
4. This prompt can be re-run months later to audit drift between code, `tasks.md`, contracts, and memory.
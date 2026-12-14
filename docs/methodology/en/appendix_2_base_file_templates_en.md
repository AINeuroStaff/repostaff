# Appendix 2. Base File Templates

*Companion to "Agentic Software Development: Project Organization Methodology"*

> © Vladimir Dubinin, November 2026. Attribution is required when using this methodology.

## Usage Notes
* Angle brackets `<...>` are placeholders — fill or remove them before use.
* Scripts use Python 3 standard library only and work on any stack; adapt target bodies in `scripts/tasks.py` for Node.js, Go, etc.
* Create Claude Code symlinks:
  ```bash
  mkdir -p .claude
  ln -s ../agents/roles .claude/agents
  ln -s ../agents/skills .claude/skills
  ```

---

## A2.1. `AGENTS.md`
```markdown
# Agent Rules — <project>

Universal rules for any AI agent. Tool specifics live in the adapter (`CLAUDE.md`, etc.).

## Project
- **What we are building:** <1–2 sentences>.
- **Stack:** <language, frameworks, DB, key libraries>.
- **Code:** `src/core/` (pure domain logic, no network/DB); `src/app/` (channels, integrations); `migrations/`, `config/`, `scripts/`, `tests/`, `infrastructure/`.
- **Current work:** `specs/features/<FEAT-NNN-...>/tasks.md`.

## Source of Truth (Descending Priority)
1. `docs/constitution.md` — immutable principles.
2. `docs/domain/rules.md` ("Mandatory Decisions") — overrides raw client sources.
3. Current feature spec `specs/features/FEAT-*/specification.md`.
4. `docs/architecture/`, `docs/api/`, `docs/data/`, `docs/security/`, `docs/operations/`, `docs/quality/`.
5. `docs/adr/decisions-log.md` — rationale behind decisions.
6. Golden benchmarks `tests/test-data/golden/` — never edit; log `OQ` and mark `xfail` on mismatch.

Raw client sources (`docs/*/sources/`, `docs/domain/reference/`) are **read-only**.
No basis in the repo? Do not invent a rule — log an assumption.
Money, user-facing copy, PII, or irreversible actions — stop and ask.

## Mandatory Task Flow (`agents/workflows/task-delivery.yaml`)
1. Read this file and pick the first open task in `tasks.md` with satisfied dependencies.
2. Gather linked requirements (`R-*`), decisions (`D-*`, `ADR-*`), and contracts.
3. Draft a plan: files, tests, risk.
4. Write failing tests first (TDD), then minimal implementation.
5. Ensure `make check` is green.
6. Mark `[x]` in `tasks.md`, update affected docs, commit `Tx.y: ...`.
7. At `CHECKPOINT`, write report to `agents/reports/` (`docs/templates/agent-report.md`), stop, wait for human.

## Prohibitions
- Secrets only in `~/.config/<project>/env`; never in code, logs, reports, or commits.
- User data only in `~/<project>-data/`; never in the repository.
- Never weaken or delete tests to get a green build; never edit golden benchmarks.
- Never modify applied migrations — add a new migration.
- No public ports, no system packages, no real users/payments without explicit Owner approval.
- Never bypass secret hooks; never run `git push --force`.
- Role permissions, budgets, and escalation: `agents/policies/`.

## Commands
`make setup` | `make check` | `make test` | `make test-unit` | `make test-int` | `make lint` | `make typecheck` | `make security` | `make docs-check` | `make accept` | `make report`
Without `make`: `tools/mk <target>`.
```

---

## A2.2. `CLAUDE.md` & `.claude/settings.json`

### `CLAUDE.md`
```markdown
# CLAUDE.md — Claude Code Adapter
@AGENTS.md

## Roles & Skills
Subagents (`agents/roles/*.md` via `.claude/agents`): `architect`, `implementer`, `tester`, `reviewer`, `docs-keeper`.
Skills (`agents/skills/*/SKILL.md` via `.claude/skills`): `implement-task`, `create-adr`, `acceptance-check`, `checkpoint-report`.
Always launch sessions from the repository root so roles and skills register.

## Context & Environment
- Read binary files (`*.xlsx`, `*.docx`, `*.pdf`) via scripts only, never with the Read tool.
- Do not load `reports/generated/` or caches as context.
- Run long-lived processes via system manager or `tmux`, not `&`/`nohup`.
```

### `.claude/settings.json`
```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(~/.config/<project>/**)",
      "Read(~/<project>-data/**)",
      "Read(<path-to-golden-originals-with-pii>/**)",
      "Read(~/.ssh/**)",
      "Edit(./docs/product/sources/**)",
      "Edit(./docs/domain/sources/**)",
      "Edit(./docs/domain/reference/**)",
      "Edit(./docs/constitution.md)",
      "Edit(./.env.example)",
      "Edit(./tests/test-data/golden/**)",
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Bash(sudo:*)",
      "Bash(npm install -g:*)"
    ]
  }
}
```

---

## A2.3. Core Scripts & Fixtures

### `Makefile` & `tools/mk`
```makefile
TARGETS := setup test test-unit test-int lint typecheck security docs-check check accept report
.PHONY: $(TARGETS)
$(TARGETS):
	@tools/mk $@
```
```bash
#!/usr/bin/env bash
set -u
cd "$(dirname "$0")/.."
exec python3 -m scripts.tasks "$@"
```

### `tests/conftest.py` (Secret-Stripping Guard)
```python
from __future__ import annotations
import pytest

SECRET_VARS = ("<SERVICE>_TOKEN", "<PAYMENT>_SECRET", "SMTP_PASSWORD", "<OWNER_IDS>")

@pytest.fixture(autouse=True)
def _no_real_secrets(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("<PROJECT>_ENV", "/nonexistent/env")
    for name in SECRET_VARS:
        monkeypatch.delenv(name, raising=False)
```

### `tools/budget-guard.sh`
```bash
#!/usr/bin/env bash
thr="${1:-95}"
cmd="${BUDGET_CMD:-}"
[ -n "$cmd" ] || { echo "budget=unknown (BUDGET_CMD not set)"; exit 0; }
pct="$(bash -c "$cmd" 2>/dev/null | grep -Eo '[0-9]+' | head -n1)"
[ -n "$pct" ] || { echo "budget=unknown"; exit 0; }
echo "budget=${pct}% threshold=${thr}%"
[ "$pct" -ge "$thr" ] && exit 3
exit 0
```

*(Companion scripts: `scripts/tasks.py`, `scripts/check_secrets.py`, `scripts/docs_check.py`, `scripts/agent_report.py`, and `infrastructure/ci/pre-commit-config.yaml`.)*

---

## A2.4. Agent Layer Summary
* **Roles (`agents/roles/`):** `architect.md` (`opus`, docs/specs only), `implementer.md` (`sonnet`, TDD via `implement-task`), `tester.md` (`sonnet`, `tests/` only, spec-driven), `reviewer.md` (`opus`, read-only `Read, Grep, Glob, Bash`, 9 review axes), `docs-keeper.md` (`haiku`, `*.md` only).
* **Policies (`agents/policies/`):** `access.md`, `budgets.md`, `escalation.md`.
* **Skills (`agents/skills/*/SKILL.md`):** `implement-task`, `create-adr`, `acceptance-check`, `checkpoint-report`.
* **Workflows (`agents/workflows/`):** `task-delivery.yaml` and `checkpoint.yaml` (`human_gate: true`).
* **Prompts (`agents/prompts/`):** `start.md`, `start-unattended.md`, `resume.md`.
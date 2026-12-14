# Приложение 2. Проекты базовых файлов

*К методике «Агентская разработка ПО: методика организации проекта»*

> © Дубинин Владимир Вячеславович, ноябрь 2026. Ссылка при использовании обязательна.

## Как пользоваться
* Угловые скобки `<...>` — места для подстановки. Перед использованием файла их нужно заполнить или удалить.
* Скрипты написаны на Python 3 (только стандартная библиотека) и работают на любом стеке; для другого стека меняются только тела функций целей в `scripts/tasks.py`.
* Символические ссылки для Claude Code:
  ```bash
  mkdir -p .claude
  ln -s ../agents/roles .claude/agents
  ln -s ../agents/skills .claude/skills
  ```

---

## П2.1. `README.md`
```markdown
# <Название проекта>

<Одно-два предложения: что делает продукт и для кого.>
Проект разрабатывается ИИ-агентами по спецификациям (spec-driven development).
Правила для агентов — `AGENTS.md`.

## Состав системы
| Часть | Где | Что делает |
| :--- | :--- | :--- |
| Ядро | `src/core/` | <чистая логика предметной области, без сети и БД> |
| Приложение | `src/app/` | <каналы, интеграции, хранение, фоновые процессы> |
| Данные | `~/<project>-data/` (вне репозитория) | <БД, файлы пользователей, резервные копии> |
| Секреты | `~/.config/<project>/env` (вне репозитория) | образец `.env.example` |

## Как запустить агентскую разработку
1. Открыть агента **в корне проекта**: `cd <путь к проекту> && claude`
2. Стартовый промпт — `agents/prompts/start.md`; продолжение — `agents/prompts/resume.md`.
3. На контрольных точках агент останавливается и пишет отчёт в `agents/reports/`.

## Команды
`make setup` | `make check` (всё перед коммитом) | `make test` | `make accept` (эталоны) | `make report`. Без `make`: `tools/mk <цель>`.
```

---

## П2.2. `AGENTS.md`
```markdown
# Правила работы агентов — <проект>

Общие правила для любого ИИ-агента. Специфика инструмента — в адаптере (`CLAUDE.md` и т.п.).

## Проект
- **Что строим:** <1–2 предложения>.
- **Стек:** <язык, фреймворки, БД, ключевые библиотеки>.
- **Код:** `src/core/` — ядро без сети и БД; `src/app/` — каналы и интеграции; `migrations/`, `config/`, `scripts/`, `tests/`, `infrastructure/`.
- **Текущая работа:** `specs/features/<FEAT-NNN-...>/tasks.md`.

## Источник истины (по убыванию приоритета)
1. `docs/constitution.md` — принципы, нарушать нельзя.
2. `docs/domain/rules.md`, раздел «Обязательные решения» — важнее исходников заказчика.
3. Спецификация текущей функции `specs/features/FEAT-*/specification.md`.
4. `docs/architecture/`, `docs/api/`, `docs/data/`, `docs/security/`, `docs/operations/`, `docs/quality/`.
5. `docs/adr/decisions-log.md` — почему сделано так.
6. Эталоны `tests/test-data/golden/` — критерий правильности ядра. Эталон не правь, запиши `OQ` и `xfail`.

Исходники заказчика (`docs/*/sources/`, `docs/domain/reference/`) — **только чтение**.
Нет основания в репозитории — не выдумывай правило: сформулируй допущение и запиши в журнал.
Вопрос о деньгах, текстах для пользователя, персональных данных или необратимом действии — остановись и спроси.

## Обязательный порядок (`agents/workflows/task-delivery.yaml`)
1. Прочитать этот файл и задачу в `tasks.md` (первая незакрытая с закрытыми зависимостями).
2. Найти связанные требования (`R-*`), решения (`D-*`, `ADR-*`), контракты.
3. Составить план: файлы, тесты, риск.
4. Тест до кода (TDD), затем минимально достаточная реализация.
5. `make check` зелёный.
6. Отметить `[x]` в `tasks.md`, обновить затронутую документацию, коммит `Tx.y: ...`.
7. На `CHECKPOINT` — отчёт в `agents/reports/` (шаблон `docs/templates/agent-report.md`), стоп, ждать человека.

## Запреты
- Секреты только в `~/.config/<project>/env`; не писать их в код, логи, отчёты, коммиты.
- Данные пользователей только в `~/<project>-data/`; не класть в репозиторий.
- Не ослаблять и не удалять тесты ради зелёного прогона; не править эталоны.
- Не менять применённые миграции — только новая миграция.
- Не открывать порты наружу, не ставить системные пакеты, не обращаться к реальным пользователям без разрешения.
- Не обходить проверку секретов при коммите; не делать `git push --force`.
- Права ролей, бюджеты и эскалация — `agents/policies/`.

## Команды
`make setup` | `make check` | `make test` | `make test-unit` | `make test-int` | `make lint` | `make typecheck` | `make security` | `make docs-check` | `make accept` | `make report`
Без `make`: `tools/mk <цель>`.
```

---

## П2.3–П2.7. Адаптер, настройки и игнорирование

### `CLAUDE.md`
```markdown
# CLAUDE.md — адаптер для Claude Code
@AGENTS.md

## Роли и навыки
Субагенты — `agents/roles/*.md` (`.claude/agents → ../agents/roles`): `architect`, `implementer`, `tester`, `reviewer`, `docs-keeper`.
Навыки — `agents/skills/*/SKILL.md` (`.claude/skills → ../agents/skills`): `implement-task`, `create-adr`, `acceptance-check`, `checkpoint-report`.
Сессия должна быть открыта из корня проекта, иначе роли и навыки не регистрируются.

## Контекст и окружение
- Бинарные документы (`*.xlsx`, `*.docx`, `*.pdf`) — только скриптом, не инструментом Read.
- Генерируемое (`reports/generated/`, кэши) как контекст не используй.
- Долгие процессы — через системный менеджер или `tmux`, не через `&`/`nohup`.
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
      "Read(<путь к оригиналам эталонов с ПДн>/**)",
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

### `.claudeignore` и `.gitignore`
* Исключаются: `.env`, `.env.*` (кроме `!.env.example`), `*.sqlite`, `*.db`, `reports/generated/*` (кроме `.gitkeep`), `.venv/`, `node_modules/`, кэши (`__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`), `dist/`, `build/`.
* В `.gitignore` явно разрешить `!.claude/settings.json`.

---

## П2.8–П2.16. Скрипты, хуки и страж бюджета

### `Makefile` и `tools/mk`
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

### `scripts/tasks.py` (ядро единых команд)
```python
from __future__ import annotations
import os, subprocess, sys
from collections.abc import Callable
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
VENV = Path(os.environ.get("VENV", ROOT / ".venv"))
PY = str(VENV / "bin" / "python")
NO_TESTS = 5

def _sh(*cmd: str) -> int:
    return subprocess.run(list(cmd), cwd=ROOT, check=False).returncode

def _bin(name: str) -> str:
    return str(VENV / "bin" / name)

def _pytest(*args: str) -> int:
    rc = _sh(PY, "-m", "pytest", "-q", *args)
    return 0 if rc == NO_TESTS else rc

def setup() -> int:
    if not Path(PY).exists():
        if rc := _sh("python3", "-m", "venv", str(VENV)): return rc
    if rc := _sh(PY, "-m", "pip", "install", "-q", "-e", ".[dev]"): return rc
    return _sh(_bin("pre-commit"), "install", "-c", "infrastructure/ci/pre-commit-config.yaml")

def test() -> int: return _pytest("-m", "not golden")
def test_unit() -> int: return _pytest("tests/unit") if (ROOT / "tests/unit").is_dir() else 0
def test_int() -> int:
    dirs = [d for d in ("tests/integration", "tests/contract", "tests/e2e") if (ROOT / d).is_dir()]
    return _pytest("-m", "not golden", *dirs) if dirs else 0
def lint() -> int: return _sh(_bin("ruff"), "check", ".")
def typecheck() -> int: return _sh(_bin("mypy"))
def security() -> int: return _sh(_bin("pip-audit"), "-l", "--progress-spinner", "off")
def docs_check() -> int: return _sh(sys.executable, "-m", "scripts.docs_check")
def check() -> int: return 1 if any(run(n) for n in ("lint", "typecheck", "test", "docs-check")) else 0
def accept() -> int:
    if not (ROOT / "tests/test-data/golden").is_dir():
        print("accept: эталонов пока нет"); return 0
    return _pytest("-m", "golden", "-rA")
def report() -> int:
    suffix = os.environ.get("SUFFIX", "")
    return _sh(sys.executable, "-m", "scripts.agent_report", *([suffix] if suffix else []))

TARGETS: dict[str, Callable[[], int]] = {
    "setup": setup, "test": test, "test-unit": test_unit, "test-int": test_int,
    "lint": lint, "typecheck": typecheck, "security": security, "docs-check": docs_check,
    "check": check, "accept": accept, "report": report,
}

def run(name: str) -> int:
    rc = TARGETS[name]()
    print(f"== {name}: OK" if rc == 0 else f"== {name}: FAIL (код {rc})", flush=True)
    return rc

def main(argv: list[str]) -> int:
    unknown = [a for a in argv if a not in TARGETS]
    if not argv or unknown:
        print(f"цели: {', '.join(TARGETS)}" + (f"; неизвестно: {unknown}" if unknown else ""))
        return 2
    rc = 0
    for name in argv: rc = run(name) or rc
    return rc

if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

### `tests/conftest.py` (защитная фикстура)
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
[ -n "$cmd" ] || { echo "budget=unknown (BUDGET_CMD не задан)"; exit 0; }
pct="$(bash -c "$cmd" 2>/dev/null | grep -Eo '[0-9]+' | head -n1)"
[ -n "$pct" ] || { echo "budget=unknown"; exit 0; }
echo "budget=${pct}% threshold=${thr}%"
[ "$pct" -ge "$thr" ] && exit 3
exit 0
```

*(Также в комплект входят `scripts/check_secrets.py`, `scripts/docs_check.py`, `scripts/agent_report.py` и `infrastructure/ci/pre-commit-config.yaml` с локальными хуками `check-secrets`, `forbid-pii-originals`, `lint`.)*

---

## П2.17–П2.33. Шаблоны знаний и намерений

* **`docs/constitution.md`**: 5–10 неизменяемых принципов с указанием способа проверки каждого.
* **`docs/domain/rules.md`**: приоритет источников, «Обязательные решения» `D-1...D-N` с отличием от исходников и ссылкой на `ADR-N`.
* **`docs/adr/decisions-log.md`**: таблицы `Принятые решения (ADR-N)`, `Допущения (A-N)`, `Открытые вопросы (OQ-N)`.
* **`docs/templates/`**: `adr.md`, `feature-spec.md`, `agent-report.md`, `skill.md`.
* **`specs/features/FEAT-001-<slug>/tasks.md`**: фазы (0. Каркас, 1. Ядро, ..., N. Эксплуатация), строки `CHECKPOINT N`, разделы «Доработки» (`B-N`) и «Дальше».

---

## П2.34–П2.52. Слой агентов (роли, политики, навыки, сценарии, промпты)

* **Роли (`agents/roles/`):**
  * `architect.md` (`model: opus`, `tools: Read, Grep, Glob, Write, Edit`; меняет только `docs/adr/`, `docs/architecture/`, `specs/`).
  * `implementer.md` (`model: sonnet`, работает по `implement-task`, лимит 3 попытки).
  * `tester.md` (`model: sonnet`, опирается на требования и `testing-strategy.md`, меняет только `tests/` и `reports/generated/`).
  * `reviewer.md` (`model: opus`, `tools: Read, Grep, Glob, Bash` — **ничего не меняет**, проверяет `git diff` по 9 осям).
  * `docs-keeper.md` (`model: haiku`, меняет только `*.md` вне исходников и Конституции).
* **Политики (`agents/policies/`):** `access.md`, `budgets.md`, `escalation.md`.
* **Навыки (`agents/skills/*/SKILL.md`):** `implement-task`, `create-adr`, `acceptance-check`, `checkpoint-report`.
* **Сценарии (`agents/workflows/`):** `task-delivery.yaml` (`pick → analyze → design → implement → verify → commit → budget → next`) и `checkpoint.yaml` (`checks → test-gaps → review → docs → report → stop`, `human_gate: true`).
* **Промпты (`agents/prompts/`):** `start.md`, `start-unattended.md`, `resume.md`.
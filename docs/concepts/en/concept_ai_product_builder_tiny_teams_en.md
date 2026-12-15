# AI Product Builder: A New Role in the Era of Autonomous SDLC

> **“I don’t write code: AI agents run development inside my repository.”**

---

## 1. Role Definition

An **AI Product Builder** is a hybrid role at the intersection of product visionary, systems architect, and AI agent orchestrator. This specialist independently turns complex business problems into working, tested, production-ready software products by managing a "virtual engineering department" directly inside a Git repository.

Unlike a casual "vibe coder" generating unverified snippets in a chat window, an **AI Product Builder** operates through formalized engineering contracts, specifications, a project Constitution, and a multi-layered automated verification pipeline.

---

## 2. Role Evolution from L2 to L5

As a team's AI SDLC maturity progresses from L2 (IDE assistant) to L5 (managed autonomy), the division of labor between humans and agents shifts fundamentally:

| Aspect | Traditional Dev (L0–L2) | Agentic Dev (`repostaff-core`, L3.5) | Autonomous SDLC (`repostaff-auto`, L5) |
| :--- | :--- | :--- | :--- |
| **Who writes code** | Developers manually | `implementer` agent via TDD | `implementer` agent in isolated sandboxes |
| **Who reviews code** | Tech lead & peers via Code Review | Independent `reviewer` agent (read-only) + `tester` | Cross-model `reviewer` + automated tests + Quality Gates |
| **Product / Business role** | Writes specs, waits for sprints | Approves epics, `D-*`, and `tasks.md`; accepts `CHECKPOINT`s | Submits product requests, clicks through live preview stands |
| **Engineering role** | Builds features and fixes bugs | Designs repo rules, resolves escalations | **Harness Engineer**: tunes pipelines, `blast radius`, evals, and feedback loops |

---

## 3. The Tiny Teams Model

In mature L4/L5 workflows, the **Tiny Teams** organizational pattern emerges: a single **AI Product Builder** (or a *Product Owner + 1–2 Harness Engineers* pairing) delivers the product output that previously required a cross-functional department of 6–10 specialists (analyst, architect, backend, frontend, QA, technical writer).

### Virtual Engineering Department in `RepoStaff`

The human never relies on a single monolithic LLM session. Instead, they orchestrate a specialized roster where each role has its own clean context, model tier, and tool-permission matrix:

1. **Owner / AI Product Builder (Human):** Business economics, money, user-facing copy, personally identifiable information (PII), the project Constitution, merging to `main`, and production actions.
2. **Architect (`architect`):** Resolving contradictions in raw client sources (`D-*`), evaluating architectural trade-offs (`ADR-*`), and decomposing features into atomic tasks.
3. **Implementer (`implementer`):** Implementing strictly one task at a time via TDD (*failing test → minimal code → green `make check`*).
4. **Tester (`tester`):** Writing negative, edge-case, and synthetic test scenarios derived from specifications rather than implementation code.
5. **Reviewer (`reviewer`):** Independent audit of `git diff` against quality axes and the Constitution with **zero write permissions**.
6. **Docs-Keeper (`docs-keeper`):** Synchronizing API contracts, schemas, `README`, and task statuses with actual code changes.

---

## 4. Core Competencies of an AI Product Builder

To manage a virtual department effectively without drowning in "AI slop," four core skills are required:

* **Product Filtering & Conflict Resolution.** AI eagerly generates code for any prompt—including flawed or contradictory ideas. The AI Product Builder filters out weak hypotheses before coding begins and locks in mandatory domain rules (`D-1...D-N`) overriding raw client materials.
* **Formalizing Invariants (Executable Constitution).** Identifying 5–10 critical product invariants (idempotency, no financial transactions without verified events, PII protection) and backing every single one with an automated test or review axis.
* **Context Management & Decomposition.** Understanding LLM constraints (attention dilution in long contexts, semantic "freezing" in KV Cache) and slicing work into small, verifiable steps linked by cross-cutting IDs (`R-*`, `D-*`, `T*`).
* **Calibrating Autonomy Boundaries (`Blast Radius`).** Clearly defining where agents may operate with full autonomy versus where they must stop at a `human gate` and escalate with structured options.
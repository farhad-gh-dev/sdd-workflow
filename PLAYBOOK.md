# The Spec-Driven, AI-First Development Blueprint

> A tool-agnostic playbook for taking any software project from idea to maintenance, where a **written specification is the source of truth** and **AI agents do the drafting under human gates**.

**Version:** 1.0 · **Scope:** any software project (web, backend, CLI, library, data) · **Works with:** Claude Code, Cursor, Copilot, Codex, Kiro, Spec Kit, or no tool at all.

---

## 0. The idea in one sentence

You don't write code and hope a spec emerges; you write the **spec**, the AI turns it into a **plan**, the plan into **small tasks**, and the tasks into **tested code** — with a **human approval gate** at every hand-off, and the spec staying alive as the single source of truth forever after.

This inverts "vibe coding." Vibe coding makes the *code* the artifact and the prompt disposable. Spec-driven development makes the *spec* the durable artifact and treats code as a regenerable output of it.

Why this matters now: studies in 2025–2026 found roughly **half of AI-generated code snippets contain a subtle bug or security issue**. Raw AI output is fast but unreliable, so the entire method is built around **specifying precisely** and **verifying relentlessly**, with humans owning the decisions that matter.

---

## 1. The ten operating principles

These are the "constitution-level" laws. Everything else in this playbook is a consequence of them.

| # | Principle | What it means in practice |
|---|-----------|---------------------------|
| 1 | **The spec is the source of truth** | Code serves the spec, not the reverse. If code and spec disagree, one of them is a bug. |
| 2 | **No code without a spec it traces to** | Every change links back to an acceptance criterion. No orphan code. |
| 3 | **AI drafts, humans decide** | The AI proposes the brief, spec, plan, tasks, and code. A human approves each at a gate. |
| 4 | **Gates are real, not decorative** | A "red" gate stops the line. You do not proceed because the AI sounded confident. |
| 5 | **Small, verifiable units** | Tasks are sized to be reviewed and tested in one sitting. Big tasks hide bugs. |
| 6 | **Test-first** | Acceptance criteria become tests *before* implementation. Tests are the guardrail against the 50%. |
| 7 | **Traceability end-to-end** | Goal → story → requirement → criterion → task → commit → test, all linked by IDs. |
| 8 | **Context is engineered, not assumed** | A constitution + an `AGENTS.md` ground every AI session. Stale context = wrong output. |
| 9 | **Specs are living documents** | Every behavior change updates the spec in the same change. The spec never rots. |
| 10 | **Regenerate over patch** | Prefer re-deriving a component from its spec to accreting fixes on top of drift. |

---

## 2. The lifecycle at a glance

Eight phases, grouped into three stages. The first two stages happen mostly in language; only the third produces code. A visual map ships alongside this playbook (`spec-driven-ai-workflow-map.svg`).

```
STAGE A — FRAME            STAGE B — DEFINE                 STAGE C — BUILD & RUN
(once per project)         (per feature / epic)             (per feature, looping)

0. Constitution  ──▶  1. Discovery ─▶ 2. Specify ─▶ 3. Plan ─▶ 4. Decompose ─▶ 5. Implement ─▶ 6. Verify ─▶ 7. Ship ─▶ 8. Operate
   AGENTS.md            brief          spec         plan        tasks            code+tests      acceptance    release    & evolve
                                       [GATE 2]     [GATE 3]    [GATE 4]         [GATE 5/loop]   [GATE 6]      [GATE 7]   [GATE 8]
                                          ▲                                                          │
                                          └──────────────── feedback: update the spec first ────────┘
```

| Phase | Stage | Produces | Exit gate |
|-------|-------|----------|-----------|
| 0 · Constitution | Frame | `constitution.md`, `AGENTS.md` | G0 ratified |
| 1 · Discovery | Frame | `product-brief.md` | G1 brief approved |
| 2 · Specify | Define | `spec.md` (the WHAT/WHY) | **G2 spec approved** |
| 3 · Plan | Define | `plan.md` + ADRs (the HOW) | G3 architecture approved |
| 4 · Decompose | Define | `tasks.md` (small, traced) | G4 tasks approved |
| 5 · Implement | Build & Run | code + tests, small PRs | G5 per-task: green + reviewed |
| 6 · Verify | Build & Run | passing suite, reviews, acceptance | **G6 feature accepted** |
| 7 · Ship | Build & Run | release + observability | G7 ship readiness |
| 8 · Operate | Build & Run | metrics, incidents, spec updates | G8 post-release review |

The two **bold** gates (G2 spec, G6 acceptance) are the ones you never skip. They are where cost-of-change is lowest (G2) and where correctness is finally proven (G6).

---

## 3. Roles

The method defines **personas**, not headcount. Solo, you switch hats. On a team, you assign them. With AI, each persona is a **prompt** (role + inputs + constraints + output format) — run as one assistant changing roles, or as separate subagents/sessions.

| Persona | Owns | Phase | Human or AI |
|---------|------|-------|-------------|
| **Analyst** | Problem framing, the brief | 1 | AI drafts → human |
| **Spec Author** (PM) | Requirements & acceptance criteria | 2 | AI drafts → human |
| **Architect** | Technical plan, ADRs | 3 | AI drafts → human |
| **Planner** (Tech Lead) | Task breakdown | 4 | AI drafts → human |
| **Implementer** | Code + tests, one task at a time | 5 | AI executes |
| **Reviewer** | Code review, security, acceptance | 6 | AI screens → human |
| **Owner / Approver** | Holds every gate | all | **Human, always** |

> The Owner is the one role AI never plays. AI can recommend "this gate is green," but a human ratifies it.

---

## 4. Artifacts and the traceability chain

Every artifact is plain Markdown in the repo, versioned with the code. Identifiers link them into one chain so any line of code can be traced back to a reason — and any requirement can be traced forward to its tests.

```
G-1  (goal, in brief)
 └─ US-001  (user story, in spec)
     └─ FR-001  (functional requirement)
         └─ AC-001  (acceptance criterion, EARS syntax)
             └─ T-001  (task)        ──▶  commit "T-001: ..."  ──▶  test_AC_001
ADR-0001 (architecture decision, referenced by plan & tasks)
NFR-001  (non-functional requirement, verified in phase 6)
```

**ID scheme:** `G-#` goals · `US-###` stories · `FR-###` functional reqs · `NFR-###` non-functional reqs · `AC-###` acceptance criteria · `ADR-####` decisions · `T-###` tasks. Commits and PRs are prefixed with the task ID; tests are named after the criterion they prove.

### Acceptance criteria use EARS

Acceptance criteria are written in **EARS** (Easy Approach to Requirements Syntax) so they are testable and unambiguous — each maps cleanly to a test:

| Pattern | Template | Example |
|---------|----------|---------|
| Ubiquitous | The `<system>` shall `<response>`. | The API shall return results as JSON. |
| Event-driven | **When** `<trigger>`, the `<system>` shall `<response>`. | When a user submits an empty query, the search shall return a 400 with message `query required`. |
| State-driven | **While** `<state>`, the `<system>` shall `<response>`. | While the index is rebuilding, search shall serve the last good snapshot. |
| Unwanted | **If** `<condition>`, **then** the `<system>` shall `<response>`. | If the datastore is unreachable, then search shall fail within 2s and log the error. |
| Optional | **Where** `<feature>`, the `<system>` shall `<response>`. | Where fuzzy matching is enabled, search shall tolerate one transposed character. |

If a criterion can't be written in EARS, it isn't specific enough to build or test yet — that's a signal, not a nuisance.

---

## 5. The phases in detail

Each phase below lists its **goal**, **inputs**, **the AI move** (the prompt you run — full prompts live in `.ai/prompts/` in the template), **output**, and the **exit gate**. Phases 2–8 repeat per feature; phases 0–1 are usually once per project.

### Phase 0 — Constitution *(Frame, once)*

- **Goal:** Fix the non-negotiables so every later AI session inherits them.
- **Inputs:** Team conventions, stack constraints, quality bar, security/compliance rules.
- **AI move:** "Interview me about principles, then draft a `constitution.md` and an `AGENTS.md`." The AI asks; you answer; it drafts.
- **Output:** `constitution.md` (principles, quality bar, definition of done) and `AGENTS.md` (build/test/run commands, conventions, directory map — the README *for agents*).
- **Exit gate — G0:** The team agrees the constitution reflects how you actually want to work. It is short enough to be read in full and is referenced (not re-explained) in every later phase.

### Phase 1 — Discovery *(Frame, per project or major initiative)*

- **Goal:** Know what problem you're solving and how you'll know it's solved, before specifying anything.
- **Inputs:** The raw idea, user signals, market/competitive context, constraints.
- **AI move:** Use the AI as a research analyst — explore the problem space, surface unknowns, draft a one-page **product brief**. Push it to ask clarifying questions rather than assume.
- **Output:** `product-brief.md` — problem, target users, vision, **goals `G-#` with success metrics**, scope, non-goals, risks.
- **Exit gate — G1:** The brief names a real problem, measurable success, and explicit non-goals. If success isn't measurable, stay here.

### Phase 2 — Specify *(Define — the WHAT and WHY)* · **critical gate**

- **Goal:** Describe behavior precisely, with zero implementation detail.
- **Inputs:** The approved brief + constitution.
- **AI move:** "From this brief, draft a spec: user stories, functional requirements, acceptance criteria in EARS, non-functional requirements, and out-of-scope. Mark anything ambiguous as `[NEEDS CLARIFICATION]` instead of guessing." Then iterate with the AI until no clarifications remain.
- **Output:** `spec.md` — `US-###`, `FR-###`, `AC-###` (EARS), `NFR-###`, explicit out-of-scope, open questions.
- **Exit gate — G2 (never skip):**
  - [ ] Every requirement traces up to a goal `G-#`.
  - [ ] Every requirement has at least one EARS acceptance criterion.
  - [ ] No `[NEEDS CLARIFICATION]` markers remain.
  - [ ] The spec says **what/why**, never **how** (no tech, no class names).
  - [ ] A new engineer could read it and know what "done" means.

> Why this gate is sacred: a defect caught in the spec costs a sentence to fix; the same defect caught after shipping costs a sprint. This is the cheapest place to be wrong.

### Phase 3 — Plan *(Define — the HOW)*

- **Goal:** Decide the technical approach the spec implies.
- **Inputs:** Approved `spec.md` + constitution + `AGENTS.md`.
- **AI move:** "Produce a technical plan that satisfies this spec: architecture, components, data model, API contracts, the test strategy, and the key trade-offs. Record each significant decision as an ADR." Challenge the first answer; ask for one alternative per major decision.
- **Output:** `plan.md` (architecture, data model, contracts, test strategy, references to `FR-###`) + `ADR-####` files for decisions.
- **Exit gate — G3:**
  - [ ] Every `FR-###`/`NFR-###` is addressed by something in the plan.
  - [ ] Each major decision has an ADR with at least one rejected alternative.
  - [ ] The plan respects the constitution (stack, security, quality bar).
  - [ ] The test strategy says how each acceptance criterion will be proven.

### Phase 4 — Decompose *(Define — the work list)*

- **Goal:** Turn the plan into small, ordered, independently verifiable tasks.
- **Inputs:** Approved `plan.md` + `spec.md`.
- **AI move:** "Break this plan into tasks. Each task: a single outcome, the acceptance criteria it implements (`AC-###`), the tests it must pass, its dependencies, and an estimate. Flag tasks that can run in parallel." Reject any task too big to review in one sitting — ask the AI to split it.
- **Output:** `tasks.md` — `T-###`, each with *Implements: AC-###*, *Tests:*, *Depends on:*, *Parallel-safe: y/n*.
- **Exit gate — G4:**
  - [ ] Every `AC-###` is covered by at least one task.
  - [ ] No task is large enough to hide a bug from review.
  - [ ] Dependencies and parallel-safe tasks are marked.

### Phase 5 — Implement *(Build & Run — the inner loop)*

- **Goal:** Build each task correctly, with tests, in a reviewable increment.
- **Inputs:** One task `T-###` + its `AC-###` + plan + constitution + `AGENTS.md`.
- **AI move (per task, red→green→refactor):**
  1. **Red:** "Write the failing tests for `AC-###` first." Confirm they fail for the right reason.
  2. **Green:** "Now implement the minimum to make these tests pass." Nothing more.
  3. **Refactor:** "Clean up without changing behavior; keep tests green."
  4. Open a small PR titled `T-###: …` that cites the spec and criteria.
- **Output:** Code + tests + a focused PR per task (or small group).
- **Exit gate — G5 (per task):** tests green, lints/types clean, diff reviewed (by a human or a *separate* reviewer agent — never the same context that wrote it), spec unchanged or updated in the same PR.

### Phase 6 — Verify *(Build & Run — prove it)* · **critical gate**

- **Goal:** Prove the feature meets the spec, not just that code runs.
- **Inputs:** The implemented feature + `spec.md` (all `AC-###`, `NFR-###`).
- **AI move:** Run three independent checks: (1) the full automated suite; (2) an **AI code review in a fresh context** for correctness, edge cases, and N+1/perf; (3) an **AI security review** (injection, authz, secrets, dependency risk). Then walk every acceptance criterion and confirm a passing test proves it.
- **Output:** Green suite, review notes resolved, an acceptance check mapping every `AC-###` → passing test.
- **Exit gate — G6 (never skip):**
  - [ ] Every `AC-###` maps to a passing, non-trivial test (no tautologies).
  - [ ] `NFR-###` (perf, security, accessibility…) are measured, not assumed.
  - [ ] Security review clean or risks accepted explicitly.
  - [ ] Spec and code agree. If they diverged, the spec was updated.

### Phase 7 — Ship *(Build & Run — release)*

- **Goal:** Release safely and be able to see and undo what you shipped.
- **Inputs:** Accepted feature.
- **AI move:** "Generate the deploy checklist for this change: migrations, feature flags, rollout plan, observability (logs/metrics/alerts), and explicit rollback triggers."
- **Output:** Release notes (from the spec), deployment, dashboards/alerts, a written rollback plan.
- **Exit gate — G7:** CI green, migrations reversible, flags configured, monitoring live, rollback trigger defined *before* rollout, approvals collected.

### Phase 8 — Operate & Evolve *(Build & Run — the loop closes)*

- **Goal:** Keep the system healthy and feed reality back into the spec.
- **Inputs:** Production signals, incidents, new requests.
- **AI move:** Use the AI for triage, monitoring summaries, incident timelines, blameless postmortems, and tech-debt audits. **Every change request re-enters at Phase 2: update the spec first, then plan, then build.**
- **Output:** Healthy metrics, postmortems, an updated backlog, and — crucially — an up-to-date spec.
- **Exit gate — G8:** Incidents have postmortems with actions; recurring toil is logged as tech debt; the spec reflects what's actually running.

---

## 6. The inner build loop (phases 5–6)

The day-to-day rhythm is a tight loop over one task at a time. Resist the urge to let the AI build the whole feature in one shot — small loops are where quality lives.

```
        ┌───────────────────────────────────────────────┐
        │  pick next task  T-###  (deps satisfied)        │
        └───────────────────────┬───────────────────────┘
                                 ▼
   ┌──── RED ────┐    ┌──── GREEN ────┐    ┌── REFACTOR ──┐    ┌──── REVIEW ────┐
   │ write tests │ ─▶ │ minimal code  │ ─▶ │ clean, keep  │ ─▶ │ fresh-context  │
   │ for AC-###  │    │ to pass tests │    │ tests green  │    │ + security     │
   └─────────────┘    └───────────────┘    └──────────────┘    └───────┬────────┘
        ▲                                                               │
        │                              green + reviewed (G5)            ▼
        └───────────────────────────────────────────────── next task / feature done → G6
```

Two rules keep the loop honest: **tests are written before the implementation**, and **the reviewer is a different context (or person) than the author** — an AI reviewing its own output in the same session mostly rubber-stamps it.

---

## 7. Gate reference

Gates are where humans stay in control. Print this table. A red gate stops the line.

| Gate | After phase | Approver | Green means |
|------|-------------|----------|-------------|
| G0 | Constitution | Team | Principles reflect how you want to work |
| G1 | Discovery | Owner | Problem + measurable success + non-goals are clear |
| **G2** | **Specify** | **Owner** | **Spec is complete, EARS-testable, no `[NEEDS CLARIFICATION]`** |
| G3 | Plan | Tech lead | Plan covers every requirement; decisions have ADRs |
| G4 | Decompose | Tech lead | Tasks are small, traced, ordered |
| G5 | each task | Reviewer | Tests green, reviewed, spec consistent |
| **G6** | **Verify** | **Owner** | **Every AC proven by a real test; security clean** |
| G7 | Ship | Owner/Ops | CI green, rollback defined, monitoring live |
| G8 | Operate | Owner | Postmortems done; spec matches production |

---

## 8. Specs are alive: the feedback rule

The most common way spec-driven development decays is **drift** — code changes, the spec doesn't, and within weeks the spec is fiction. One rule prevents it:

> **Every change to behavior enters at Phase 2 and updates the spec in the same change set.** A bug fix updates the acceptance criterion that should have caught it. A new request updates the requirements before any code is touched. A PR that changes behavior either *cites* an existing criterion or *adds/edits* one.

This is what makes "regenerate over patch" (Principle 10) possible: because the spec is always current, you can delete a messy component and have the AI rebuild it from the spec with confidence.

---

## 9. Right-sizing the method

The blueprint scales down as well as up. Match ceremony to stakes.

| Context | How to apply it |
|---------|-----------------|
| **One-line fix / typo** | Skip the heavy phases. Still: update the spec if behavior changes, still write/keep a test. |
| **Small feature (solo)** | Collapse phases 2–4 into one short `spec.md` with inline tasks. Keep G2 and G6. One person plays every persona. |
| **Standard feature (team)** | Full eight phases, one feature folder, all gates. The default. |
| **Large/greenfield system** | Add a discovery spike, more ADRs, and split the spec into multiple feature folders under `docs/specs/`. |
| **Regulated / high-risk** | Add explicit security and compliance gates; require two human approvers at G2 and G6; keep an audit trail via the ID chain. |

The non-negotiables at every size: a spec exists, behavior changes go through it, and acceptance criteria are proven by tests (G2 + G6).

---

## 10. Anti-patterns to watch for

- **Vibe-coding past the spec.** Letting the AI build before G2 is approved. The whole method collapses.
- **Implementation leaking into the spec.** "Use a Redis cache" belongs in the plan, not the spec. The spec says *how fast*, not *with what*.
- **Mega-tasks.** A task you can't review in one sitting will smuggle in bugs. Split it.
- **Confidence as evidence.** "The AI seems sure" is not a passing gate. Tests are.
- **Self-review.** The context that wrote the code is the worst judge of it. Review in a fresh session or by a different person.
- **Tautological tests.** AI sometimes writes tests that assert `true == true` or mirror the implementation. Read the tests; make them prove the criterion.
- **Spec drift.** Shipping behavior changes without updating the spec. Within a month the spec is a lie.
- **Context rot.** A stale `AGENTS.md`/constitution silently steers the AI wrong. Update them when conventions change.
- **Over-ceremony on trivia.** Running eight phases for a copy tweak. Right-size it (§9).

---

## 11. Quickstart — your first day

1. **Copy the template** (`spec-driven-ai-starter-kit.md`) into a new or existing repo so you have `.ai/`, `docs/`, `AGENTS.md`.
2. **Fill the constitution** (`/.ai/constitution.md`) and `AGENTS.md` — 30–60 minutes. Have the AI interview you using `.ai/prompts/00-constitution.md`.
3. **Run discovery** with `.ai/prompts/01-discovery.md` → produce `docs/product/brief.md`. Approve G1.
4. **Pick one thin slice** of value. Run `.ai/prompts/02-specify.md` → `docs/specs/0001-…/spec.md`. Iterate to zero clarifications. **Approve G2.**
5. **Plan → decompose → build** with prompts 03–06, looping one task at a time.
6. **Ship and operate** with prompts 07–08. When the next request arrives, return to step 4.

You'll feel the method "click" the first time a change request makes you edit the spec *before* the code — and the AI produces exactly what you meant on the first try.

---

## 12. Tool-agnostic by design

The artifacts are plain Markdown, so they move across tools. Map the generic names to whatever you use:

| Generic artifact | Spec Kit | Kiro | Claude Code / Cursor / Codex |
|------------------|----------|------|------------------------------|
| Agent context | `AGENTS.md` | steering: `product/tech/structure.md` | `CLAUDE.md`, `.cursor/rules`, `AGENTS.md` |
| Constitution | `memory/constitution.md` | steering docs | `.ai/constitution.md` + context file |
| Spec (what/why) | `spec.md` via `/specify` | `requirements.md` (EARS) | `docs/specs/…/spec.md` |
| Plan (how) | `plan.md` via `/plan` | `design.md` | `docs/specs/…/plan.md` |
| Tasks | `tasks.md` via `/tasks` | `tasks.md` | `docs/specs/…/tasks.md` |
| Execute | `/implement` | "Run tasks" | agent runs the task with the prompt |

`AGENTS.md` is an open standard (stewarded under the Linux Foundation's Agentic AI Foundation) read by 20k+ repos and most major agents, which is why it's the default context file here. If your tool prefers `CLAUDE.md` or `.cursor/rules`, keep `AGENTS.md` as the source and have those files include it.

---

## 13. Sources & further reading

- GitHub Spec Kit — toolkit & methodology (constitution → specify → plan → tasks → implement): https://github.com/github/spec-kit and https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
- Amazon Kiro — spec-driven IDE, requirements/design/tasks + EARS: https://kiro.dev/docs/specs/ and https://kiro.dev/docs/specs/best-practices/
- BMAD-METHOD — agentic agile, agent personas across the lifecycle: https://github.com/bmad-code-org/BMAD-METHOD
- AGENTS.md — open standard for agent context files: https://agents.md/ and https://github.com/agentsmd/agents.md
- "Spec-Driven Development: From Code to Contract in the Age of AI Coding" (arXiv): https://arxiv.org/abs/2602.00180
- Martin Fowler — "Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl": https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- IBM — "What is Spec-Driven Development?": https://www.ibm.com/think/topics/spec-driven-development
- Microsoft for Developers — "Spec-Driven Development: A Spec-First Approach to AI-Native Engineering": https://developer.microsoft.com/blog/spec-driven-development-ai-native-engineering

---

*This playbook is itself a living document. Treat it as your project's `constitution` for process: adapt it, version it, and keep it honest.*

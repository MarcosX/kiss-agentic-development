---
name: writing-plans
description: Use when specs or requirements are clear and before moving to implementation
---

## Preconditions

**Requirements must be clear before writing plans.** You need a clear problem/goal, acceptance criteria or success definition, and scope (what's in/out). If you have a PRD from kiss-agentic-product's `problem-framing` skill, use it directly.

The handoff PRD is `prd-<slug>.md`; `<slug>` is the handoff ID (kebab-case). Quote that slug in the plan so the artifact is traceable. Five required handoff fields (other PRD template sections still apply): Problem Statement, Evidence, Success Criteria, Prioritized Scope (In/Out), Assumptions & Risks. The PRD's `## Evidence` section must contain discovery evidence (user quotes/observations), not runtime evidence. Runtime evidence belongs in AC evals, not the PRD.

If requirements are vague, missing, or you need to explore and frame the problem first:
1. Stop and ask the user to provide a PRD/spec with the five handoff fields above, OR
2. Direct them to kiss-agentic-product's `problem-framing` skill to frame the problem first
3. Do NOT guess at requirements - get clarity first

**Codebase exploration is fine** - read the codebase to understand existing patterns, architecture, and constraints to write an executable plan. This is to understand *how* to implement given clear requirements, not to figure out *what* to build.

Write agent-executable implementation plans, assuming zero codebase context.

**Why the review comes first:** You read the plan you meant, not what is on the page. A fresh reviewer sees only what is written — and your executor is a fresh agent with zero context who turns every gap into a question or a blocking stop. Catch it in review, not mid-run.

Track these steps before starting — in whatever form the harness provides (a TODO tool, a project TODO file, or a plain action-item list). Each step names the artifact that proves it.

- Extract ACs → build the coverage list in the plan
- Write the plan to `<prefix>-plan.md` (2-3 key words, never `plan.md`)
- Quiz the user on granularity, dependencies, HITL/AFK, and each HITL human action → approval
- Dispatch a plan reviewer → write `## Review log` (findings + resolutions, or "reviewed, no findings")
- Apply findings → hand off to executing-plans once the Review log exists. **REQUIRED BACKGROUND:** You MUST understand executing-plans

<IMPORTANT>
Every task must be self-contained: exact file paths, exact commands with expected outputs, and a clear definition of done. Every step is one atomic action; placeholder stubs (`[run command]`, `[add endpoint]`, ellipsis) are forbidden — each step runs verbatim from the plan.

Coding tasks carry a behavioral contract, not implementation code — the test-first loop is owned by practicing-tdd (write the failing test first, watch it fail for the expected reason, then make it pass, then run the full suite, then refactor). Non-coding tasks (docs, config, CI/CD) skip the loop: simple change→verify→commit.

The template below guarantees every task is executor-runnable. Merge local ticket conventions into it — keep the Test: file path.
</IMPORTANT>

# Approach

Reduce scope first: remove features not justified by design or requirements — YAGNI is an active filter.

Slice vertically: thin end-to-end cuts through every layer (schema → API → logic → tests → UI), each demoable alone. Type each task HITL (needs a named human decision or action the agent cannot make) or AFK (the agent can finish it alone), blockers first. An HITL task names the human action, its options, and where the answer is recorded so execution can pause and resume; prefer AFK where possible. Only load `reference/slicing-guide.md` for the full template and ordering edge cases.

Cover ACs: extract acceptance criteria from the design, prompt, or other sources, then map every AC to a task as you create it. An AC with no task is a gap; a task with no AC, scope creep.

Prove behavior, not just spec: tests and review cannot show the app works at runtime. Every coding AC gets a runtime eval; non-coding ACs get a lightweight verify. Evals run after all tasks complete.

# Plan document

**Use this outline for plans**

````markdown
# [Feature name] Implementation Plan

**Goal**: [One sentence on what and why]

**Architecture**: [2-3 sentences with approach, key components and patterns]

**Acceptance Criteria:**

- AC-1: [testable statement] [owned by: Task N, Task M]
- AC-2: [testable statement] [owned by: Task N]

---

## Task N: [Task Name]

**Category:** Coding | Non-coding
**Type:** HITL | AFK
**Human action (HITL only):** [exact question and options for the human partner; record the answer on this task's **Human decision:** line]
**Human decision (HITL only):** [blank in the plan; filled during execution]
**Satisfies:** AC-1, AC-2

**Files:**

- Create: [path to files that need to be created]
- Modify: [path to files that should be modified]
- Test: [path to test files — REQUIRED for Coding tasks]

**Coding template** — use when Category is Coding:

The test-first loop is owned by practicing-tdd; the plan supplies the contract, not the code. Do not embed test code, expected-failure text, or implementation code in a coding task. A contract that needs a code sample to be understood is underspecified — write precise semantics instead.

**Contract** (REQUIRED — precise enough that a fresh executor can write a deterministic failing test without guessing):

- Function/endpoint signature and semantics
- Named edge cases with expected results
- Error conditions and what they raise/return

[Behavioral contract text — this is the plan author's main deliverable for a Coding task]

**Fragile exception**: DB migrations, external integrations, and config changes that affect data or availability use literal step-by-step instructions with exact commands and expected output (as in the Non-coding template) instead of a contract.

**Done when**:

- Contract behavior verified through the test-first loop (failing test watched for the expected reason, then green, then refactored)
- Full test suite passes with no regressions
- Lint shows no errors or warnings
- Application builds locally

---

**Non-coding template** — use when Category is Non-coding (docs, config, CI/CD, dependency bumps):

1. Make change

[description of what to change, with exact values]

2. Verify

[how to confirm — read output, parse file, dry run, etc.]

3. Commit

```bash
git add path/to/files
git commit -m 'chore: description'
```

**Done when**:

- Change is confirmed correct

---

## AC Evals

Every coding AC gets an eval. Non-coding ACs get a lightweight verify. Evals run after all tasks complete.

### [AC-N] Eval: [AC title]

**Procedure:**

[Prescriptive, step-by-step commands the eval subagent will execute against the running application. Include exact commands, ports, assertions, and the tooling the project uses (Playwright, WireMock, curl, maestro, etc.). The procedure must produce observable runtime evidence — not test output, not git diff.]

1. Start the app:
   [exact command]
2. Set up dependencies (stubs, mocks, seed data):
   [exact commands]
3. Exercise the behavior:
   [exact commands — API calls, UI navigation, CLI invocation]
4. Assert expected outcome:
   [what the runtime evidence must show — response body, screenshot, log line, DB state]

**Expected runtime evidence:** [concrete description of what the eval will capture — e.g. "HTTP 200 response with JSON body matching schema, server log showing no errors"]

**Dependencies:** [which ACs must be validated first, or "None" if standalone]

## Review log

<findings and how each was resolved, or "reviewed, no findings">
````

## Writing Eval Procedures

Evals are prescriptive — the plan specifies exact commands and assertions, not vague intent. The eval subagent follows the procedure literally.

**Project-aware tooling**: Use whatever the project already uses. If the project has Playwright, use Playwright for UI assertions. If it uses WireMock for stubs, reference the stub definitions. If it uses maestro for mobile, reference maestro flows. Don't introduce new tooling in the eval.

**Runtime evidence only**: The procedure must produce output from a running system — HTTP responses, logs, screenshots, DB query results, process output. Test runner output, git diff, type-check, and lint are not runtime evidence.

**Non-coding evals**: Lightweight — confirm the artifact exists and contains the expected content.

**Dependencies**: If AC-2's eval requires AC-1 to be validated first (e.g., checkout depends on catalog), declare it. The orchestrator defers evals with unmet dependencies.

## Plan Review

Before finalizing, dispatch a subagent to review the plan with `reference/plan-review.prompt.md` for AC coverage gaps, ambiguous steps, incomplete specs, or HITL tasks missing a human action, options, or decision location. Apply fixes in the main session, then record them in `## Review log`; if the reviewer reports nothing, write `reviewed, no findings`.

## Checklist

- Every AC maps to a named task (via **Satisfies** field)
- Each task has a **Satisfies** field referencing its ACs
- Each task has a Category and Type; HITL tasks also name the human action, options, and where the decision is recorded
- Exact file paths always
- Complete code (never "add code here") for Non-coding tasks, AC eval procedures, and exact contract values — coding implementation code is delegated to practicing-tdd. Fragile-exception tasks (DB migrations, external integrations, config affecting data/availability) may use literal steps instead of a contract.
- Exact commands with expected output
- Every task has a "Done when:" statement
- Every coding AC has an eval with prescriptive steps and expected runtime evidence
- Every non-coding AC has a lightweight verify step
- No eval relies on test output, git diff, type-check, or lint as runtime evidence
- The plan ends with a `## Review log` — findings and resolutions, or "reviewed, no findings"

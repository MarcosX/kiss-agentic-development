---
name: debugging
description: Use when debugging any bug, error, test failure, crash, or unexpected behavior. Triggered by error output, stack traces, crash logs, failure reports, or verbal descriptions of incorrect behavior.
---

The goal is not to stop the error — it's to be able to say why the fix works.

Every bug is a claim about a system you can't see. Make the system show what's
wrong before you change anything. Guessing looks fast; evidence is the route to
a fix you can defend.

## The Loop

Read the error completely: stack trace, line numbers, paths. Check recent
changes — diff, config, dependencies, deploys. Reproduce when you can. For
multi-component systems, capture what enters and leaves each boundary; edge
facts outrank assumptions in the middle. When investigating across components,
see `reference/gather-evidence.prompt.md` for a structured evidence report.

State one suspected cause as a specific, falsifiable claim. Change the smallest
thing that could confirm or deny it — one variable at a time. Never stack
fixes: each unverified change is another bug.

## Tracked steps

Track these steps before starting, in whatever form the harness provides (a
task tracker, a project TODO file, or a plain action-item list). Do not use
checkbox rendering. Each step names the artifact that proves it.

- Gather evidence -> evidence report (quoted error/symptom, recent changes, boundary facts)
- Form one hypothesis -> single falsifiable claim
- Capture runtime reproduction -> reproduction procedure + before evidence (run before any source edit); if feasible also capture a failing automated probe
- Confirm root cause -> claim tied to observed evidence
- Close with terminal state -> chosen state artifact (Investigation Report, small-fix Debug Report, big-fix handoff artifact, or inconclusive report)

## Runtime reproduction

Primary proof is observable runtime evidence from a running or runnable system:
process output, HTTP response, log line, DB state, or screenshot. The
reproduction procedure must be prescriptive and rerunnable. Capture before
evidence, then capture after evidence using the same procedure when a fix is
applied.

Invalid primary proof: test-runner output, git diff, type-check, lint, or build
success. These may serve only as regression guards, not proof that the bug is
gone.

## Diagnostic probes and small fixes

A failing test or reproduction script may falsify a hypothesis and may serve as
a regression guard, but it is not the reproduction artifact. For a small code
fix, when feasible write and watch a failing automated probe before changing
source and follow practicing-tdd red-green for the code change.
**REQUIRED BACKGROUND:** practicing-tdd when applying a small code fix.
Runtime before/after reproduction remains the primary proof.

## Small fix vs big fix

A small fix stays in debugging only when all are true: root cause confirmed by
runtime evidence; change localized (~1-2 files); no contract, API, schema,
data-migration, cross-service, or product decision; verified by rerunning the
same reproduction procedure; no rollout or plan-worthy sequencing.

Any trigger hands off: multi-component change, contract/API/schema change, data
migration or backfill, unclear acceptance criteria or scope, more than 2 files
or new behavior beyond defect correction, or rollout/environment complexity.

## Terminal states

- No code change warranted -> write an Investigation Report (no Fix section); record disposition, prevention, and monitoring; next step none.
- Small fix -> apply fix, rerun the same procedure and capture after evidence, run the project's existing targeted checks for touched files as regression guards (record command + result, e.g. relevant test/lint/typecheck command) and label them guards not primary proof, write a small-fix Debug Report; next step none.
- Big fix / needs plan -> do not implement; write `.opencode/plans/<issue>-investigation.md` handoff artifact and hand off to `writing-plans` with that file as input; next step writing-plans. **REQUIRED BACKGROUND:** writing-plans.
- Inconclusive -> write an Investigation Report with ruled-out hypotheses and the missing evidence/access/data needed; stop; next step collect missing evidence.

When writing the report, see `reference/debug-report.md`. When reviewing a
debug artifact before handoff, see `reference/debug-review.prompt.md`.

## Big-fix handoff artifact

The handoff artifact must contain: symptom/problem; reproduction procedure and
before evidence; root-cause claim (confirmed or suspected, with evidence);
impact/scope; success criteria as observable runtime behavior; candidate
acceptance criteria; constraints, risks, and assumptions; out of scope; next
step = `writing-plans`.

## The user's suspected cause

The user offers "I think it's X" — often confidently. Treat it as the first
hypothesis, not a lead. Do not endorse or restate it until evidence exists;
restating an unchecked guess makes it look confirmed.

## When you're stuck

Three fixes with the bug still present means you're not iterating on evidence.
Stop changing things. Question the fundamentals — the architecture, the
pattern, the inherited assumption. Bring your partner in before a fourth
attempt.

## Why evidence first is the fast path

The evidence-first loop is the shortest route to "I'm sure this is fixed." A
prescriptive reproduction names what's missing before the change and confirms
what changed after it. Without runtime evidence, every fix is a fresh guess and
the bug keeps finding you.

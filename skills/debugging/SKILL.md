---
name: debugging
description: Use when debugging any bug, error, test failure, crash, or unexpected behavior. Triggered by error output, stack traces, crash logs, failure reports, or verbal descriptions of incorrect behavior.
---

The goal is not to stop the error — it is to explain why it happens, fixed or not. Every bug is a claim about a hidden system. Make it show what's wrong before changing anything. Here, evidence means runtime evidence: observable output from a running or runnable system. Diffs and test runs are context or guards, not proof.

## The Loop

Read the error and recent changes (diff, config, dependencies, deploys). Reproduce if possible. For multi-component systems, capture boundary inputs/outputs; edge facts outrank assumptions. When investigating across components, see `reference/gather-evidence.prompt.md`.

State one falsifiable cause claim. Change one variable at a time. Never stack fixes.

## Tracked steps

Track these before starting, in harness-provided form. Each names its proving artifact.

- Gather runtime evidence -> evidence report (quoted error/symptom, recent changes, boundary facts)
- Form one hypothesis -> single falsifiable claim
- Capture runtime reproduction -> reproduction procedure + before runtime evidence (run before any source edit); capture a failing automated probe when feasible
- Confirm root cause -> claim tied to observed runtime evidence
- Close with terminal state -> chosen state artifact (Investigation Report, with big-fix handoff or inconclusive variants; or small-fix Debug Report)

## Runtime reproduction

Primary proof is observable runtime evidence from a running or runnable system: process output, HTTP response, log line, DB state, or screenshot. The procedure must be prescriptive and rerunnable. Capture before and after runtime evidence with the same procedure when a fix is applied.

Invalid primary proof: test-runner output, git diff, type-check, lint, or build success. Use these only as regression guards, not proof.

## Diagnostic probes and small fixes

A failing test or script may falsify a hypothesis and serve as a regression guard, but is not the reproduction artifact. For a small code fix, when feasible write and watch a failing probe before changing source, then follow practicing-tdd red-green. **REQUIRED BACKGROUND:** You MUST understand practicing-tdd. Runtime before/after reproduction remains primary proof.

## Small fix vs big fix

Small fix stays only when all are true: root cause confirmed by runtime evidence; localized (~1-2 files); no contract, API, schema, data-migration, cross-service, or product decision; verified by rerunning the same procedure; no rollout or plan-worthy sequencing.

Any trigger hands off: multi-component work, contract/API/schema change, data migration/backfill, unclear ACs/scope, >2 files or new behavior beyond the defect, or rollout/environment complexity.

## Terminal states

- No code change warranted -> Investigation Report (no Fix section); record disposition, prevention, monitoring; next step none.
- Small fix -> apply fix, rerun same procedure, capture after runtime evidence, run targeted checks as regression guards (record command + result; not primary proof), write small-fix Debug Report; next step none.
- Big fix / needs plan -> do not implement; write `.opencode/plans/<issue>-investigation.md` handoff artifact and hand off to `writing-plans` with that file as input; next step writing-plans. **REQUIRED BACKGROUND:** You MUST understand writing-plans.
- Inconclusive -> Investigation Report with ruled-out hypotheses and missing runtime evidence/access/data; stop; next step collect missing runtime evidence.

When writing a report, see `reference/debug-report.md`. When reviewing before handoff, see `reference/debug-review.prompt.md`.

## Big-fix handoff artifact

Must contain: symptom/problem; reproduction procedure + before runtime evidence; root-cause claim (confirmed/suspected + runtime evidence); impact/scope; success criteria as observable runtime behavior; candidate ACs; constraints, risks, assumptions; out of scope; next step = `writing-plans`.

## The user's suspected cause

"I think it's X" is the first hypothesis, not a lead. Do not endorse or restate it until runtime evidence exists; an unchecked guess looks confirmed.

## When you're stuck

Three fixes with the bug still present means you are not iterating on runtime evidence. Stop. Question fundamentals — architecture, pattern, inherited assumption. Bring your partner in before a fourth attempt.

## Why runtime evidence first is the fast path

Runtime evidence first is the shortest route to confidence. A prescriptive reproduction shows what is missing and what changed. Without runtime evidence, each fix is another guess.

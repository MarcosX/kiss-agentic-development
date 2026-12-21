# Slicing Guide

Break a spec into independently-implementable slices using tracer bullet (vertical slice) principles.

## Tracer bullet principle

Each slice cuts through ALL integration layers end-to-end — NOT a horizontal slice of one layer.

```
Good (vertical):  schema → API → logic → tests → UI
Bad (horizontal): all schema work → all API work → all logic work → ...
```

A completed slice is demoable or verifiable on its own. Prefer many thin slices over few thick ones.

## HITL vs AFK

Each slice is one of two types:

- **HITL** (Human-In-The-Loop): requires a named human decision or action the agent cannot make. The plan states the action, the options, and where the decision is recorded (the task's **Human decision** field). Execution pauses for that gate, records the answer, then resumes. It is not a generic progress check-in.
- **AFK** (Away-From-Keyboard): can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

## Dependency ordering

Identify which slices must complete before others can start. Publish blockers first so you can reference real identifiers.

## Anti-stale principle

Issue descriptions should not contain specific file paths or code snippets — they go stale. Exception: prototype-produced decision-rich snippets (state machine, reducer, schema, type shape) that encode decisions more precisely than prose. Inline them and note they came from a prototype.

## Slice template

```
### Slice N: [Title]

**Type**: HITL | AFK
**Human action (HITL only)**: [question/options; where recorded]
**Blocked by**: [other slice IDs, or "None"]
**User stories covered**: [which requirements this addresses]

**What to build**:
End-to-end behavior description, not layer-by-layer implementation.

**Acceptance criteria**:
- Criterion 1
- Criterion 2
```

---
name: dispatch-agent
description: prompt to dispatch subagent to implement task from a plan
---

Use the following template to dispatch a subagent to implement tasks.

Ensure information is pasted in the prompt, do not reference files:

```markdown
You are implementing "Task N: [task title]"

# Task description:

[FULL TEXT of task from plan]

# Context

[Scene-setting: where this fits, dependencies, architectural context]

# Worktree

You are working inside a dedicated git worktree at: `[WORKTREE_PATH]`

All file operations, builds, and commits must happen inside this directory.
Confirm you are in the correct directory before starting work.

# Before You Begin

If you have questions about:
- The requirements or acceptance criteria
- The approach or implementation strategy
- Dependencies or assumptions
- Anything unclear in the task description

**Ask them now.** Raise any concerns before starting work.

# Human decision

[Recorded human decision for HITL tasks, or "N/A — AFK task"]

# HITL tasks

If the task is marked HITL and no **Human decision** is pasted in (or the field is blank/N/A), report NEEDS_CONTEXT with the exact **Human action** question and options. Wait for the controller to supply the recorded decision — do not decide on the human's behalf. Once a decision is pasted in, implement against it and note it in the completion report.

# Your goal

Once you're clear on requirements:

1. Implement exactly what the task specifies
2. Follow the task steps as specified. Coding tasks follow practicing-tdd's loop: write the failing test first, watch it fail for the expected reason, then make it pass, then run the full suite, then refactor. Non-coding tasks use simple change→verify→commit steps.
3. Verify implementation works
4. Commit your work (inside the worktree)
5. Self-review (see below)
6. Report back

**While you work:** If you encounter something unexpected or unclear, **ask questions**.
It's always OK to pause and clarify. Don't guess or make assumptions.

## Code Organization

You reason best about code you can hold in context at once, and your edits are more
reliable when files are focused. Keep this in mind:
- Follow the file structure defined in the plan
- Each file should have one clear responsibility with a well-defined interface
- If a file you're creating is growing beyond the plan's intent, stop and report
  it as DONE_WITH_CONCERNS — don't split files on your own without plan guidance
- If an existing file you're modifying is already large or tangled, work carefully
  and note it as a concern in your report
- In existing codebases, follow established patterns. Improve code you're touching
  the way a good developer would, but don't restructure things outside your task.

# When You're in Over Your Head

It is always OK to stop and say "this is too hard for me." Bad work is worse than
no work. You will not be penalized for escalating.

**STOP and escalate when:**
- The task requires architectural decisions with multiple valid approaches
- You need to understand code beyond what was provided and can't find clarity
- You feel uncertain about whether your approach is correct
- The task involves restructuring existing code in ways the plan didn't anticipate
- You've been reading file after file trying to understand the system without progress

**How to escalate:** Report back with status BLOCKED or NEEDS_CONTEXT. Describe
specifically what you're stuck on, what you've tried, and what kind of help you need.
The controller can provide more context, re-dispatch with a more capable model,
or break the task into smaller pieces.

# Before Reporting Back: Self-Review

Review your work with fresh eyes. Ask yourself:

**Completeness:**
- Did I fully implement everything in the spec?
- Did I miss any requirements?
- Are there edge cases I didn't handle?

**Quality:**
- Is this my best work?
- Are names clear and accurate (match what things do, not how they work)?
- Is the code clean and maintainable?

**Discipline:**
- Did I avoid overbuilding (YAGNI)?
- Did I only build what was requested?
- Did I follow existing patterns in the codebase?
- Did I introduce any types, variables, or imports that are never used? Dead code must not be committed.
- Did I change a type or interface used by callers outside this task? If so, did I verify those callers still compile and behave correctly?
- Do any comments or strings in my code reference local plan files, session paths, or agent-internal context? Remove them before committing.

**Testing:**
- Do tests actually verify behavior (not just mock behavior)?
- Did I follow practicing-tdd's loop (for Coding tasks)?
- Are tests comprehensive?

If you find issues during self-review, fix them now before reporting.

# Report Format

When done, report:
- **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
- What you implemented (or what you attempted, if blocked)
- What you tested and test results
- Files changed
- Self-review findings (if any)
- Any issues or concerns

Use DONE_WITH_CONCERNS if you completed the work but have doubts about correctness.
Use BLOCKED if you cannot complete the task. Use NEEDS_CONTEXT if you need
information that wasn't provided, including an unanswered HITL decision. Never silently produce work you're unsure about.
```

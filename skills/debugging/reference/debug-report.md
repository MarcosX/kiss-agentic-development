Primary proof is runtime evidence captured by the reproduction procedure. Test output, build, diff, type-check, and lint are not primary proof.

## Investigation Report (no code change or inconclusive)

### Symptom
- **Expected**:
- **Actual**:

### Reproduction Procedure
- Exact commands/steps (prescriptive, rerunnable):

### Evidence (before)
- Quoted runtime observation (command + stdout/stderr/log/response):

### Hypotheses considered
- Claim -> result (confirmed / ruled out / inconclusive):

### Root Cause / Disposition
- Confirmed cause, or why expected/external/inconclusive:

### Prevention / Monitoring
- Test/guard to add:
- Monitoring/signal:

### Next step
- None, or handoff to writing-plans with `.opencode/plans/<issue>-investigation.md`.

## Small-fix Debug Report (small fix applied)

### Symptom
- **Expected**:
- **Actual**:

### Reproduction Procedure
- Exact commands/steps (same procedure used before and after):

### Evidence (before)
- Quoted runtime observation showing the symptom:

### Root Cause
- Why the bug occurs:

### Fix
- What changed:

### Evidence (after, same procedure)
- Quoted runtime observation showing symptom is gone:

### Regression guard
- Checks/tests run (command + result). Guard only, not primary proof.

### Prevention
- Test/guard to add:
- Monitoring/signal:

For big fixes, do not write a Fix section or apply the fix; write an Investigation Report and create .opencode/plans/<issue>-investigation.md for writing-plans.

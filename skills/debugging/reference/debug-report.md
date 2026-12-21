Primary proof is runtime evidence captured by the reproduction procedure. Test output, build, diff, type-check, and lint are not primary proof.

## Investigation Report (no code change, inconclusive, or big-fix handoff)

### Symptom
- **Expected**:
- **Actual**:

### Reproduction Procedure
- Exact commands/steps (prescriptive, rerunnable):

### Runtime evidence (before)
- Quoted runtime observation (command + stdout/stderr/log/response):

### Hypotheses considered
- Claim -> result (confirmed / ruled out / inconclusive):

### Root Cause / Disposition
- Cause + status (confirmed / suspected / inconclusive) + runtime evidence, or why expected/external:

### Prevention / Monitoring
- Test/guard to add:
- Monitoring/signal:

### Next step
- None (no code change warranted), collect missing runtime evidence (name what is missing; inconclusive), or handoff to writing-plans with this report as `.opencode/plans/<issue>-investigation.md` (big fix).

### Big-fix handoff fields (add when handing off)
- Impact/scope:
- Success criteria (observable runtime behavior):
- Candidate ACs:
- Constraints / risks / assumptions:
- Out of scope:

## Small-fix Debug Report (small fix applied)

### Symptom
- **Expected**:
- **Actual**:

### Reproduction Procedure
- Exact commands/steps (same procedure used before and after):

### Runtime evidence (before)
- Quoted runtime observation showing the symptom:

### Root Cause
- Why the bug occurs:

### Fix
- What changed:

### Runtime evidence (after, same procedure)
- Quoted runtime observation showing symptom is gone:

### Regression guard
- Checks/tests run (command + result). Guard only, not primary proof.

### Prevention
- Test/guard to add:
- Monitoring/signal:

For big fixes, do not write a Fix section or apply the fix; save this Investigation Report as `.opencode/plans/<issue>-investigation.md` for writing-plans.

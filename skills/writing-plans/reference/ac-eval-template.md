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

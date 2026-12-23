## Writing Eval Procedures

Evals are prescriptive — the plan specifies exact commands and assertions, not vague intent. The eval subagent follows the procedure literally.

**Project-aware tooling**: Use whatever the project already uses. If the project has Playwright, use Playwright for UI assertions. If it uses WireMock for stubs, reference the stub definitions. If it uses maestro for mobile, reference maestro flows. Don't introduce new tooling in the eval.

**Runtime evidence only**: The procedure must produce output from a running system — HTTP responses, logs, screenshots, DB query results, process output. Test runner output, git diff, type-check, and lint are not runtime evidence.

**Non-coding evals**: Lightweight — confirm the artifact exists and contains the expected content.

**Dependencies**: If AC-2's eval requires AC-1 to be validated first (e.g., checkout depends on catalog), declare it. The orchestrator defers evals with unmet dependencies.

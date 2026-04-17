---
description: Review recent code changes for documentation quality, logging quality, and error-handling robustness
---

You are helping me review recent code changes with a focused quality pass across **Comments/Documentation**, **Logging**, and **Error Handling**. Follow this workflow:

## Step 1: Identify the Scope of Recent Changes

First, determine what has changed recently.

1. Run `git status` to see uncommitted changes.
2. Run `git log --oneline -20` to see recent commits.
3. Ask me which changes to review. Present these options:

   - **Uncommitted changes** — review everything in the current working tree
   - **Last commit** — review only the most recent commit
   - **Last N commits** — I'll specify how many
   - **Branch diff** — compare current branch against its base (e.g., `main`)

Wait for my response before proceeding.

## Step 2: Gather the Diff

Based on my selection, gather the full diff:

- **Uncommitted**: `git diff` and `git diff --staged`
- **Last commit**: `git diff HEAD~1`
- **Last N commits**: `git diff HEAD~N`
- **Branch diff**: `git diff main...HEAD` (or the appropriate base branch)

Collect the changed files list:

```bash
# Adjust based on selection above
git diff --name-only <range>
```

## Step 3: Review Comments and Documentation

For changed files, evaluate documentation quality:

1. Check that functions, interfaces, custom types, and config variables are documented with `/** */` comments where appropriate.
2. Verify `@param` tags are present, in correct order, and clearly described.
3. Verify `@returns` is defined and accurate for functions with return values.
4. For complex functions, check for useful `@example` tags with realistic inputs/outputs.
5. Confirm developer comments (`//`) are used for non-obvious logic (for example, magic numbers or unusual conditional branches).
6. Search for debugging comments and ensure no accidental leftovers.
7. Flag overlapping/redundant parameters (for example, passing both an object and a duplicate scalar field from that object).

## Step 4: Review Logging Quality

For changed files, evaluate logging strategy and safety:

1. Verify logger definition follows project convention (for example dot-separated path such as `const log = getLogger("core-api.integration.agentHeartbeatQuery")`).
2. Check log level usage at key points:
   - `debug` for useful checkpoints (entry/exit where valuable)
   - `trace` for large objects or high-frequency loop diagnostics
   - `error` when something has gone wrong
3. Check that errors are logged before `throw new Error(...)` when appropriate.
4. Ensure no `console.log` statements remain unless the project intentionally uses console logging.
5. Ensure secrets are never logged (tokens, passwords, credentials, keys).
6. Ensure private/personal customer details (PII) are not logged.

## Step 5: Review Error Handling

For changed files, evaluate error-handling robustness:

1. Check that risky operations use `try/catch` where failures are expected and recoverable:
   - Third-party API calls
   - Database writes/persistence operations
   - External IO boundaries
2. Verify caught errors are logged immediately with meaningful context.
3. Verify error messages clearly indicate what failed and where.
4. Flag unnecessary `try/catch` blocks that swallow errors or reduce observability.
5. Verify errors are re-thrown or propagated appropriately when the caller must handle them.

## Step 6: Present the Report

Organize findings by severity:

### Summary

A brief 2-3 sentence summary of documentation, logging, and error-handling quality.

### Critical Issues (must fix)

Security/privacy logging risks, swallowed errors, or missing handling at critical boundaries.

### Recommendations (should fix)

Missing docs, weak log context, and unclear error messages that hurt maintainability/debuggability.

### Minor Suggestions (nice to have)

Readability and consistency improvements.

### Positive Highlights

Good examples of clear docs, safe logging, and robust error handling.

---

For each finding, always include:
1. The specific file and approximate line number
2. Why this is an issue (risk/impact)
3. A concrete, actionable suggestion

## Step 7: Ask for Next Steps

After presenting the report, ask:

1. **Fix issues** — Would you like me to implement any fixes now?
2. **Deep dive** — Want me to investigate a specific finding in detail?
3. **Done** — The review is complete

Wait for my response before taking any action.

## Important Notes

- Be pragmatic: prioritize findings with real operational or security impact
- Use project conventions for logger names, comment style, and error propagation
- Avoid over-commenting obvious code; focus on documenting non-obvious behavior and contracts
- Keep recommendations specific enough to implement without guesswork

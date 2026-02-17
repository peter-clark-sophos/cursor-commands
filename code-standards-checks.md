---
description: Review recent code changes for pattern consistency, code duplication, and reuse opportunities
---

You are helping me review recent code changes to ensure they follow established patterns in the codebase and identify opportunities to reduce duplication. Follow this workflow:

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

Also collect the list of changed files:

```bash
# Adjust based on selection above
git diff --name-only <range>
```

## Step 3: Understand Established Patterns

For each changed file, examine the surrounding codebase to understand the established patterns. This is the most critical step — you need deep context.

### 3a. Sibling File Analysis

For each changed file, read 2-3 sibling files (files in the same directory or files that serve a similar purpose) to understand:

- **Naming conventions**: How are variables, functions, types, files, and exports named?
- **File structure**: What is the standard ordering of imports, types, constants, hooks, components, exports?
- **Error handling**: How do similar files handle errors? Are there shared error patterns or utilities?
- **State management**: What patterns are used for state (hooks, context, stores, services)?
- **API patterns**: How are API calls structured? Are there service layers, query hooks, or fetch utilities?
- **Type patterns**: How are types/interfaces defined and organized? Inline vs. separate files?
- **Test patterns**: If tests were changed, how are sibling tests structured?
- **Component patterns**: For UI components — how are props typed, how is styling done, what composition patterns are used?

### 3b. Shared Utility Discovery

Search the codebase for existing shared utilities, hooks, helpers, and components that the new code might benefit from:

```bash
# Look for shared utilities, hooks, helpers, constants, and components
# Adapt these searches to the project structure
```

Search in common locations:
- `src/utils/`, `src/helpers/`, `src/lib/`
- `src/hooks/`, `src/composables/`
- `src/components/common/`, `src/components/shared/`
- `src/services/`, `src/api/`
- `src/constants/`, `src/config/`
- `src/types/`, `src/models/`

### 3c. Import Pattern Analysis

Check what the changed files import from, and what their sibling files import from, to understand the dependency graph and identify commonly used shared code.

## Step 4: Perform the Review

Analyze the diff against the established patterns. Organize findings into these categories:

### Category 1: Pattern Deviations

Identify where the new code deviates from established patterns in the codebase. For each deviation:

- **File**: path to the file
- **Line(s)**: approximate line numbers
- **Pattern**: describe the established pattern (cite a specific sibling file as reference)
- **Deviation**: describe how the new code differs
- **Suggestion**: how to align with the established pattern

Examples of what to look for:
- Different naming conventions than sibling files
- Different file/code structure or ordering
- Inconsistent error handling approach
- Different state management pattern than similar features
- Inconsistent API call patterns
- Type definitions that don't match the project conventions
- Missing or inconsistent use of shared constants/enums
- Different logging or debugging patterns
- Inconsistent use of comments or documentation
- Functions that grew too large or combine unrelated responsibilities compared with sibling files
- Files that mix unrelated functions/types/interfaces and are hard to discover or reuse

### Category 2: Code Duplication

Identify code in the diff that duplicates logic already present elsewhere in the codebase. For each instance:

- **File**: path to the new/changed file
- **Line(s)**: approximate line numbers of the duplicated code
- **Existing code**: path and line numbers of the existing similar code
- **Suggestion**: how to refactor (extract shared utility, use existing helper, create shared component, etc.)

Examples of what to look for:
- Utility functions that replicate existing helpers
- Components that duplicate existing shared components
- API call patterns that should use an existing service layer
- Repeated type definitions that could be shared
- Copied validation logic
- Duplicated string formatting, date handling, or data transformation
- Similar conditional logic that could be abstracted

Also check for dead code artifacts introduced by refactors:
- Unused imports
- Unused variables/constants/types

### Category 3: Reuse Opportunities

Identify existing code in the codebase that the new code could leverage but currently doesn't. For each opportunity:

- **File**: path to the new/changed file
- **Existing utility**: path to the underused existing code
- **Benefit**: what would be gained by using it (consistency, fewer lines, tested code, etc.)

Also include simplification opportunities:
- Logic that can be expressed more clearly with fewer branches
- Repeated guard clauses that can be centralized
- Overly complex transformations that can use existing utilities

### Category 4: Positive Observations

Note where the new code does a good job following established patterns, or introduces improvements that could be adopted more broadly.

### Category 5: Deleted Code Verification

When code is removed, verify the deletion is safe and complete. For each finding:

- **File**: path to the changed file
- **What was removed**: brief description of removed behavior
- **Risk**: what might have been unintentionally lost (important function, logging, business signal, error traceability)
- **Suggestion**: how to verify or restore needed behavior

Include dependency cleanup checks:
- If removed code previously depended on a library, verify that dependency is not still listed unnecessarily in `package.json`
- If still listed, verify whether it is used elsewhere before recommending removal

## Step 5: Present the Report

Present findings organized by severity:

### Summary

A brief 2-3 sentence summary of the overall quality of the changes relative to established patterns.

### Critical Issues (must fix)

Pattern deviations or duplication that could cause bugs, maintenance issues, or significant inconsistency.

### Recommendations (should fix)

Pattern alignment and reuse opportunities that would meaningfully improve code quality.

### Minor Suggestions (nice to have)

Small style or convention tweaks, minor deduplication.

### Positive Highlights

Good practices observed in the changes.

---

For each finding, always include:
1. The specific file and approximate line number
2. A concrete example from the existing codebase showing the established pattern
3. A clear, actionable suggestion
4. For simplification findings, a concise "simpler alternative" direction

## Step 6: Ask for Next Steps

After presenting the report, ask:

1. **Fix issues** — Would you like me to fix any of the identified issues?
2. **Deep dive** — Want me to explore any specific finding in more detail?
3. **Done** — The review is complete

Wait for my response before taking any action.

## Important Notes

- Always cite specific sibling files when describing "established patterns" — never make assumptions without evidence
- Focus on patterns that are consistently used across multiple files, not one-off exceptions
- Be pragmatic: don't flag minor style differences that have no impact on readability or maintainability
- If the codebase itself is inconsistent in some area, note that rather than picking a side
- Prioritize findings that reduce maintenance burden and improve consistency
- When suggesting refactoring, consider the scope of the change — sometimes a small duplication is acceptable if the refactor would be too large
- Always run a quick simplification pass: ask whether each new block can be made clearer or shorter without reducing readability
- Treat unused imports/variables as actionable cleanup items unless intentionally retained with a clear reason

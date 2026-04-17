---
description: Review recent code changes and evaluate whether tests properly cover the new or modified code
---

You are helping me review recent code changes to ensure the associated tests actually test the new code and to identify any testing gaps. Follow this workflow:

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

Collect the list of changed files and categorize them:

```bash
# Adjust based on selection above
git diff --name-only <range>
```

Separate the changed files into two groups:
- **Source files** — production code (e.g., components, services, hooks, utilities, models)
- **Test files** — test specs, feature files, step definitions, page objects, test utilities

## Step 3: Understand the Source Changes

For each changed source file, read the full diff to understand:

- **New functions/methods** — what was added and what does it do?
- **Modified functions/methods** — what changed in the behavior?
- **New branches/conditions** — new `if`/`else`, `switch`, `try`/`catch`, error handling paths
- **New edge cases** — null checks, empty states, boundary conditions, error states
- **New API calls or data transformations** — services, fetch calls, data mapping
- **New UI states** — loading, error, empty, success, disabled, conditional rendering
- **New props or configuration** — new inputs that change component behavior
- **Removed code** — functionality that was deleted (tests for this may now be invalid)
- **Date/time logic** — parsing, formatting, timezone behavior, DST/hour rollovers, and epoch units (milliseconds vs seconds)

Build a checklist of **what should be tested** based on the source changes.

## Step 4: Analyze Existing Tests

### 4a. Find Related Test Files

For each changed source file, locate corresponding test files:

- Check for co-located tests (e.g., `Component.test.tsx` next to `Component.tsx`)
- Check standard test directories (e.g., `__tests__/`, `test/`, `tests/`, `spec/`)
- Check for feature files (e.g., `*.feature` in BDD projects)
- Check for page objects and step definitions related to the changed components
- Search for any test file that imports or references the changed source file
- Verify whether a complementary unit test file exists for the source file (for example, `foo.ts` and `foo.test.ts`)

### 4b. Evaluate Changed Test Files

For each test file that was added or modified in the diff, perform a detailed analysis:

1. **Read the full test file** (not just the diff) to understand the complete test suite
2. **Read the source file being tested** to understand what the tests should cover
3. For each test case, determine:
   - **What it actually tests** — trace the assertions back to actual source code behavior
   - **Whether it tests new code** — does it exercise the newly added or changed logic?
   - **Whether it's a shallow test** — does it just check that something renders without verifying meaningful behavior?
   - **Whether it mocks away the thing it should test** — are mocks hiding the real logic?
   - **Whether assertions are meaningful** — do the assertions verify the actual behavior change, or do they just assert on static/trivial values?
   - **Whether test structure is clear** — does the test follow a readable Setup / Mocks / Run test / Asserts flow?
   - **Whether test data is realistic** — do values reflect believable domain scenarios instead of placeholder-only data?
   - **Whether date/time behavior is validated** — where relevant, are time-based paths explicitly tested (including mocked current time, for example with `advanceTo`)

### 4c. Evaluate Unchanged Test Files

For each source file that changed but whose tests were NOT updated:

1. Find the existing test file
2. Determine if the existing tests still cover the modified behavior
3. Identify if the changes introduced new behavior not covered by any existing test
4. Identify missing complementary unit test files for changed source files

## Step 5: Perform the Evaluation

Analyze the test coverage against the source changes. Organize findings into these categories:

### Category 1: Tests That Don't Actually Test the New Code

Tests that were added or modified but don't exercise the new or changed source code. For each:

- **Test file**: path and test name/description
- **Source file**: the file it claims to test
- **Problem**: explain specifically why the test doesn't cover the new code
- **What it actually tests**: what the test does verify (if anything)
- **What it should test**: what the test needs to verify to cover the source changes
- **Suggested fix**: concrete guidance on how to rewrite the test

Common issues to look for:
- Tests that assert on pre-existing behavior only, not the new behavior
- Tests that mock the very function or module being tested
- Tests that only check component rendering without verifying new interactive behavior
- Tests that use snapshot assertions where behavioral assertions are needed
- Tests that verify implementation details (e.g., function was called) instead of outcomes
- Tests that have assertions so broad they'd pass even if the new code was removed
- Tests that pass whether or not the relevant source change is present (try mentally reverting the source change — would the test still pass?)
- Copy-pasted tests from other suites that weren't adapted to the new code

### Category 2: Testing Gaps

Source code changes that have no corresponding test coverage. For each:

- **Source file**: path and line numbers of the untested code
- **What changed**: describe the new or modified behavior
- **Risk level**: Low / Medium / High (based on complexity and potential for bugs)
- **Suggested tests**: describe 1-3 specific test cases that should be written
- **Test location**: where the test should be added (existing file or new file)

Prioritize gaps by risk level. Things to flag:
- New conditional branches with no test for each path
- New error handling with no test that triggers the error path
- New edge cases (null, empty, boundary values) with no corresponding test
- New API calls or data transformations with no test for success and failure
- New UI states (loading, error, empty, disabled) with no test
- Modified functions where tests only cover the old behavior
- Deleted code where existing tests may now be testing dead paths
- Changed source files that do not have a complementary unit test file
- Date/time-related behavior with no tests for formatting, timezone, DST/hour changes, or epoch units

### Category 3: Weak or Fragile Tests

Tests that technically cover the new code but are unreliable or low-value. For each:

- **Test file**: path and test name
- **Problem**: describe the weakness
- **Suggestion**: how to strengthen the test

Common weaknesses:
- Over-reliance on implementation details (will break on refactor)
- Assertions on mocked return values instead of real behavior
- No negative test cases (only happy path)
- Hardcoded test data that doesn't exercise boundary conditions
- Tests that depend on execution order or shared mutable state
- Tests that are hard to read because setup/mocks/execution/assertions are interleaved
- Feature files with low-level, implementation-specific steps that are not English-readable to non-developers

### Category 4: Positive Observations

Note tests that are well-written and properly cover the new code. Call out good practices.

## Step 6: Present the Report

### Summary

A 2-3 sentence assessment of overall test quality for the recent changes. Include:
- How many source files changed vs. how many have adequate test coverage
- The most critical gap or issue

### Critical Issues (must fix)

Tests that don't test what they claim to, or significant coverage gaps for complex/risky code.

### Recommendations (should fix)

Testing gaps for moderate-risk changes, weak assertions that should be strengthened.

### Minor Suggestions (nice to have)

Additional edge case coverage, test readability improvements.

### Positive Highlights

Well-written tests and good testing practices observed.

---

For each finding, always include:
1. The specific file and test name
2. The corresponding source code that needs coverage
3. A concrete, actionable suggestion with enough detail to implement

## Step 7: Ask for Next Steps

After presenting the report, ask:

1. **Fix tests** — Would you like me to fix or rewrite any of the problematic tests?
2. **Add missing tests** — Would you like me to write tests for the identified gaps?
3. **Deep dive** — Want me to examine any specific finding in more detail?
4. **Done** — The review is complete

Wait for my response before taking any action.

## Important Notes

- Always read the actual source code being tested, not just the diff — you need full context to evaluate tests
- The core question for every test is: "If I reverted the source change, would this test fail?" If not, the test isn't testing the new code
- Be pragmatic — not every line needs a test. Focus on behavior, edge cases, and error paths
- Consider the testing patterns already established in the codebase and align suggestions accordingly
- When suggesting new tests, follow the existing test style and framework conventions in the project
- Distinguish between unit tests, integration tests, and e2e/BDD tests — different gaps may need different types of tests
- For BDD projects, ensure `.feature` steps are high-level and understandable by out-of-house testers with no code context
- For time-sensitive logic, explicitly check test coverage for mocked current time and unit/format consistency

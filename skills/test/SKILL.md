---
name: test
description: >
  Writes unit tests and business logic tests for a built feature, runs them, scores the results, produces a QA handover document, and suggests concrete code changes for anything that fails. Use this skill after project has built a feature. Triggers on "test this feature", "write tests for X", "run tests", "run test", "QA handover for X", "test the build", or any request to verify a feature works against its value map. Requires a value map and a build.md in meta/features/[slug]/. If the feature hasn't been built yet, direct the user to run the project skill first.
---

# Test

Test closes the loop between the value map and the code. It has three outputs: working tests (unit + business logic), a QA handover document for manual verification, and a scored report with concrete suggestions for anything that fails.

The value map is the spec. Every business rule, validation, edge case, and acceptance criterion in it should be traceable to either an automated test or a manual QA scenario — if it isn't, it's a gap.

## The chain

```
meta       → product foundation
valuemap   → what the feature must do
delta      → updates requirements
project    → builds the code
test       → verifies the code against the spec     ← this skill
```

## Outputs

```
meta/features/[feature-slug]/
├── value-map-v1.md
├── build-v1.md
├── test-report-v1.md     ← this skill (tested build-v1)
├── qa-v1.md              ← this skill (QA doc for build-v1)
├── delta-v2.md
├── value-map-v2.md
├── build-v2.md
├── test-report-v2.md     ← this skill (tested build-v2)
├── qa-v2.md              ← this skill
└── history.md            ← append-only timeline; this skill appends an entry

[project test directory]/      ← unit + business logic tests (follows project conventions)
    └── [feature-slug]/
        ├── [feature].unit.test.[ext]
        └── [feature].logic.test.[ext]
```

**Version numbers match the value map and build version they correspond to.** Testing `build-v2.md` produces `test-report-v2.md` and `qa-v2.md`. Never overwrite existing test reports or QA docs — each test run is a permanent record.

## The process

### Step 1 — Read everything

Read in this order:
1. `meta/product.md`, `meta/business-rules.md`, `meta/technical.md`, `meta/design.md`, `meta/telemetry.md`, `meta/security.md`
2. `meta/features/[feature-slug]/` latest value map
3. `meta/features/[feature-slug]/build.md`
4. Every file listed under "Files created" and "Files modified" in `build.md`

Extract from the value map:
- All business rules (each one must be tested)
- All validations and their error behaviors
- All edge cases
- All side effects
- All acceptance criteria

Extract from `build.md`:
- What was built, what was assumed, what was explicitly not covered
- Any known gaps — these become manual QA scenarios, not automated tests

If `build.md` doesn't exist, check whether the feature has been built by looking for the files the value map implies. If the feature hasn't been built, stop and tell the user to run the **project** skill first.

### Step 2 — Survey the test environment

Before writing a single test:

1. Find the project's existing test files. Understand the testing framework in use (Jest, Vitest, pytest, RSpec, etc.), file naming conventions, folder structure, and how tests are run.
2. Find the test runner command (from `package.json`, `Makefile`, `pyproject.toml`, etc.).
3. Look at 1–2 existing tests to understand the assert style, mock patterns, and setup/teardown conventions in this project.
4. Check coverage tooling — is there a coverage command? What threshold does the project use?

Build tests that look native to this project — same framework, same style, same conventions.

### Step 3 — Write unit tests

Unit tests verify individual functions, components, or modules in isolation. For each file created or modified by `project`, write unit tests that cover:

- **Happy path:** the function does what it's supposed to do with valid input
- **Boundary conditions:** minimum/maximum values, empty inputs, null/undefined
- **Each validation rule** from the value map: does the validator reject what it should reject and accept what it should accept?
- **Each error state:** does the function return/throw the right thing on failure?

Name tests descriptively — the test name should read as a statement of behavior:
```
✓ returns null when email field is empty
✓ rejects submission when user is not authenticated
✓ applies free-tier rate limit after 100 requests
```

### Step 4 — Write business logic tests

Business logic tests verify that the feature satisfies its value map end-to-end. These are higher-level than unit tests — they test flows, not functions.

For each **business rule** in the value map, write at least one test that proves it holds. For each **edge case**, write a test that exercises it. For each **side effect** (record created, email sent, webhook fired), write a test that verifies it happens exactly when it should and doesn't happen when it shouldn't.

Structure each business logic test as a readable scenario:

```
describe("checkout flow — payment validation")
  it("blocks checkout when cart total exceeds user's credit limit")
  it("allows checkout when user has an active promo code that covers the difference")
  it("does not charge the card if inventory check fails after payment intent created")
```

The goal: someone who hasn't read the value map can read the test suite and understand exactly what the feature is supposed to do.

### Step 5 — Run the tests

Run the full test suite using the project's test runner. Capture:
- Total tests: how many ran
- Passed: count and percentage
- Failed: count, with the full error message and stack trace for each
- Skipped: count
- Coverage: line/branch coverage if the tooling supports it

If the test runner isn't set up or the command isn't clear, tell the user what command to run and ask them to share the output.

### Step 6 — Score and analyze

After running, produce a score for the feature:

```
Score: [X/Y tests passed] ([Z]%)
Coverage: [line]% lines, [branch]% branches

Business rules covered:    [N]/[total from value map]
Validations covered:       [N]/[total from value map]
Edge cases covered:        [N]/[total from value map]
Acceptance criteria:       [N]/[total from value map]
```

For each failure, diagnose the root cause:
- Is it a **test bug** (the test is wrong, not the code)?
- Is it a **code bug** (the code doesn't do what the value map requires)?
- Is it a **spec gap** (the value map didn't specify this clearly enough)?

This distinction matters. A test bug means fix the test. A code bug means fix the code. A spec gap means run **delta** to update the value map before fixing anything.

### Step 7 — Write test-report-v[N].md

Write `meta/features/[feature-slug]/test-report-v[N].md` where N matches the build and value map version being tested:

```markdown
# Test Report: [Feature Name]
**Version:** v[N]
**Value Map version:** v[N]
**Build version:** v[N]
**Date:** [YYYY-MM-DD]
**Test run:** [test runner command used]

## Score
| Metric | Result |
|---|---|
| Tests passed | X / Y (Z%) |
| Line coverage | Z% |
| Branch coverage | Z% |
| Business rules covered | N / total |
| Validations covered | N / total |
| Edge cases covered | N / total |
| Acceptance criteria | N / total |

## Failures

### [Test name]
**Type:** code bug / test bug / spec gap
**Error:** [error message]
**Root cause:** [diagnosis]
**Suggested fix:** [concrete change — file, function, what to change]

## Coverage gaps
Value map items with no corresponding test:
- [ ] [Business rule / edge case / acceptance criterion] — [why it wasn't covered]

## Build suggestions
Concrete changes recommended based on failures and gaps:

1. **[File path]** — [What to change and why, referencing the value map rule it violates]
2. ...
```

### Step 8 — Write qa-v[N].md

Write `meta/features/[feature-slug]/qa-v[N].md` — the handover document for manual QA. This is for a human tester, written in plain language, not code.

```markdown
# QA Handover: [Feature Name]
**Version:** v[N]
**Value Map version:** v[N]
**Build version:** v[N]
**Build date:** [from build-v[N].md]
**Prepared:** [YYYY-MM-DD]

## Feature overview
[One paragraph: what this feature does and who it's for.]

## Setup / preconditions
[What state the app needs to be in before testing. Test accounts, seed data, feature flags.]

## Test scenarios

### Scenario 1: [Happy path name]
**Precondition:** [Starting state]
**Steps:**
1. [Step]
2. [Step]
**Expected result:** [What should happen]
**Pass/fail:** [ ]

### Scenario 2: [Validation case]
...

### Scenario N: [Edge case name]
...

## Automated test coverage
The following are covered by automated tests and do not need manual verification:
- [Business rule / behavior]
- ...

## Known gaps
The following are NOT covered by automated tests and require manual verification:
- [Gap from build.md or test-report.md]

## Out of scope
The following are explicitly not part of this feature and should not be tested here:
- [Out of scope item]
```

Cover every acceptance criterion from the value map in either an automated test or a manual QA scenario. Nothing should fall through.

### Step 9 — Append to history.md

Append an entry to `meta/features/[feature-slug]/history.md`:

```markdown
---
## [YYYY-MM-DD] — Test Run v[N]
**Skill:** test
**Build version:** v[N]
**Score:** X / Y passed (Z%)
**Coverage:** [line]% lines, [branch]% branches
**Failures:** [count] — [one-line summary of each failure]
**Build suggestions:** [count] changes recommended
**Reports:** test-report-v[N].md · qa-v[N].md
```

### Step 10 — Present results and suggestions

After writing all files, tell the user:

> "Tests run. Score: [X/Y passed, Z%].
>
> **[N] failures:** [one-line summary of each]
> **[N] coverage gaps:** [one-line summary]
>
> Build suggestions in `meta/features/[feature-slug]/test-report-v[N].md`.
> QA handover at `meta/features/[feature-slug]/qa-v[N].md`."

If there are code bugs to fix, offer to apply the suggested changes immediately. If there are spec gaps, offer to run **delta** to update the value map first.

## Principles

**The value map is the oracle.** A test that passes but contradicts the value map is wrong. A piece of code that passes tests but violates a business rule is broken. Always trace back to the value map.

**Tests are documentation.** The test suite should read as a spec of the feature's behavior. A new engineer should be able to read the tests and understand exactly what the feature does and doesn't do.

**Failures are information.** A failing test isn't a problem to suppress — it's the system working as intended. Diagnose before fixing. A code bug and a spec gap require completely different responses.

**Don't test the framework.** Unit tests cover your code, not library internals. If a test is essentially verifying that React renders or that the ORM saves a record, it's not adding value.

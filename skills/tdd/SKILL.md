---
name: tdd
description: "Use when the user asks for TDD, a failing test first, or a focused regression test for a bug fix, or when a bug has a clear, cheap local test target. Skip when the test path is unclear, expensive, hardware-only, or not requested."
---

# TDD Bug Fix

When fixing a bug with a clear, cheap test path, make the broken behavior executable before changing production code. The goal is a focused regression test that fails before the fix and passes after it.

Do not force a test when it would be impractical. If the available test would require broad harness setup, brittle mocks, slow end-to-end infrastructure, hardware-only state, vague reproduction steps, or large unrelated fixture churn, skip adding a new test and use the closest useful executable verification instead.

## Workflow

1. **Understand the bug.** Identify the intended behavior, current behavior, affected path, and smallest observable reproduction.
2. **Choose the narrowest executable check.** Prefer the closest unit, component, integration, or regression test already used for that codepath. If no practical test path is obvious, do not create a new framework from scratch just to satisfy the workflow.
3. **Write the failing test first.** Add the smallest focused test that would have caught the bug. Test intended behavior, not implementation internals.
4. **Run the new test before fixing.** Confirm it fails for the intended reason. If it passes or fails for an unrelated reason, fix the test or reproduction before editing production code.
5. **Fix the bug.** Make the smallest production change that satisfies the intended behavior while preserving nearby contracts.
6. **Rerun the regression test.** Confirm the test passes, along with nearby tests.

## If a failing test is impractical

Use the closest executable regression check instead: a targeted script, manual reproduction command, log assertion, or focused integration check.

Prefer no new test over a bad test. A bad test mostly tests mocks, mirrors current implementation internals, depends on timing or unrelated global state, or would be deleted immediately after proving the fix.

## Guardrails

- Do not weaken or alter existing assertions merely to match a wrong implementation.
- Keep the regression test focused on the bug. Avoid unrelated fixture churn.
- Make the test deterministic where possible and state the exact signal locked down.

## Final response

Report evidence, not just the outcome:

- Name the failing-before test or executable check and the failure it produced.
- Name the passing-after test run and any nearby validation performed.
- If failing-before evidence could not be demonstrated, state why and describe the closest verification used instead.

## Boundary & Stop Conditions

- **Out of boundary**: Skip forced unit-test scaffolding for hardware-only state, flaky wall-clock timing, vague repros, or massive unrelated harness churn.
- **Forbidden wrong defaults**: Never weaken existing assertions to match broken code, write mock-mirroring tests that pass vacuously, or claim failing-before evidence without running the test first.
- **Fail-closed stop**: If no cheap executable repro exists, emit `[OUT_OF_BOUNDARY]` or `[BLOCKED_MISSING_PREREQ]` and state the closest verifiable check instead of inventing a fake test.

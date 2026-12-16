---
name: implement-small-change
description: Implement narrowly scoped code changes with focused validation. Use for small bug fixes, tweaks, and features.
disable-model-invocation: true
---

# Implement Small Change

Use the smallest workflow that can prove the requested behavior without hiding risk.

## 1. Establish the boundary

Before editing:

1. Read the applicable repository instructions and inspect the current Git status/diff. Preserve unrelated user changes.
2. State the requested observable outcome in one sentence and identify the smallest check that could prove it.
3. Follow the user's and repository's instructions for code navigation. Where neither specifies a tool, prefer available symbol and caller searches for code and text search for configuration and literals.
4. Locate the exact symbols or configuration involved. Inspect relevant callers, callees, tests, contracts, and runtime path using the selected discovery tools.
5. Classify semantic impact. Do not classify by file count alone; a one-line shared-contract change can be broad, while several colocated files can still be one local change.

Do not ask the user for facts that can be discovered from the repository, runtime, logs, or tools.

## 2. Apply the scope gate

Treat the change as small when all of these are true:

- The request has one clear behavior and an unambiguous expected result.
- The affected callers and downstream behavior are understood.
- The change stays within one module or established seam.
- A focused check can detect the requested behavior or original bug.
- The change is easy to reverse and does not perform destructive or external state changes.

Look for hidden scope in shared contracts, schema changes, authentication, permissions, privacy, payments, transactions, concurrency, cache invalidation, and domain rules. If the change is larger than it looked, explain which callers or contracts are affected and follow the project's usual workflow within the authorized scope.

Pause only the affected work when a material decision or permission is missing. Summarize the impact and ask for what is missing. Reuse decisions and permissions already given.

If a bug is hard to reproduce or its cause remains uncertain, pass the symptom, evidence, and limits on edits, tools, and verification to `$diagnosing-bugs`. The handoff grants no additional permission.

## 3. Make the smallest coherent change

- For behavior changes and bug fixes, use `$tdd` one observable behavior at a time. Add or update a unit test, confirm it fails for the expected reason, then make the smallest change that passes. For a bug, reproduce the reported symptom and identify its cause before fixing it.
- Use the existing public interface and test setup. If a unit test cannot exercise the behavior, report the gap. Never mock the behavior under test or weaken a valid assertion. Obtain approval before adding test infrastructure.
- Avoid adjacent refactors, speculative abstractions, formatting churn, dependency upgrades, and unrelated cleanup.
- Preserve current public interfaces and domain language unless the requested outcome explicitly requires changing them.
- Reassess scope if new evidence reveals additional affected callers or behavior.

## 4. Validate proportionately

By default, run only the individual unit tests added or changed for this task. Confirm they ran and passed on the final code, then stop testing. If the runner cannot isolate them or the results leave a question open, report what remains unverified.

Run other tests, whole files or suites, API or UI checks, or formal `$code-review` only when the user explicitly requests them. Stay within the requested scope even if the change grows.

Inspect the final diff and status for unintended edits, debug instrumentation, and contract drift.

Do not commit or push unless the user or applicable repository workflow requests it.

## 5. Report the evidence

Report:

- The observable result.
- The root cause for a bug, when established.
- The files or symbols changed.
- The exact validation commands or interactions and their results.
- Any remaining risks or gaps in the evidence.

Never claim the change is safe merely because the diff is small.

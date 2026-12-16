# Behavior-preserving path

Compare the same observable behavior before and after the refactor, within the verification scope in [the main workflow](../SKILL.md).

1. **Baseline.** Inspect existing coverage. Where the plan identifies a gap, add a focused unit test that captures today's behavior, quirks included. Run only authorized cases before changing production code. Report pre-existing failures separately.
2. **Refactor** in small steps. Preserve valid assertions. If a test depends on an internal detail that moved, keep its observable expectation intact.
3. **Compare.** Run the same authorized cases on the final code and compare results. Stop at green. Where no comparable cases could run, review the diff against the plan and report the behavior as unverified.

**Review focus**: behavior drift, such as changed error handling, ordering, defaults, empty or null handling, and side effects.

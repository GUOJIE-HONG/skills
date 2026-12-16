# Behavior-changing path

1. **Test first.** Use `$tdd` for each behavior the plan changes. Confirm one unit test fails for the expected reason, then make the smallest change that passes it. Keep the run within [the agreed verification scope](../SKILL.md).
2. **Old tests.** Update a test that asserts the old behavior only where the plan says that behavior changes. Any other test turning red is a regression to fix.
3. **Breaking changes.** Update every caller and contract the plan lists in the same change. Keep a compatibility path only where the plan calls for one.
4. **Close.** Confirm the authorized cases actually ran and passed on the final code. Stop testing at green and name any changed behavior those cases could not establish.

**Review focus**: the new behavior matches the plan, and nothing outside the plan's scope changed behavior.

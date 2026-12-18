---
name: implement-spec-sequentially
description: Implement a spec's approved business tickets one at a time on one integration branch. Use for ticket-scoped unit TDD followed by one combined review and targeted integration tests.
disable-model-invocation: true
---

# Implement Spec Sequentially

## Establish the run

Read project instructions and the ordered ticket list from `$to-business-tickets` or an equivalent source. Check sequence, blockers and agreed test interfaces against the spec. Resolve missing decisions once before affected work. A verified ticket commit satisfies its downstream dependencies within this run, even while the tracker stays open. A dependency conflict or unfinished external blocker stops the sequence. Never skip ahead.

Inspect Git status and preserve unrelated changes. Record the starting commit as the fixed base, then create one local integration branch for the spec. When resuming, reuse the branch and **original** base. Verify completed tickets against commits and test evidence. Keep the base and progress in the session.

## Work in strict sequence

Start one fresh implementer subagent for the current ticket on the shared integration branch. Verify its Green evidence and commit against the ticket without rerunning tests before starting the next. No per-ticket branches, worktrees, merges or parallel implementation. If fresh workers are unavailable, ask before changing the execution model.

Pass the worker only its ticket, relevant spec sections or precise pointers, decisions, prerequisite interfaces and commit references, plus the rules below. Keep exploration local to relevant symbols and callers. Avoid replaying the conversation, reading every ticket or delegating another exploration pass.

### Worker instructions

1. Use `$tdd` at the agreed public unit boundary. Cover one missing behavior at a time. Run the new or changed unit test and confirm Red for the expected reason. Implement the smallest change to reach Green. An infrastructure failure does not count as Red.
2. For Green, run **only the individual unit tests added or changed for this ticket so far**, including earlier cycles of this ticket. Verify that the intended cases ran. Repeat for the remaining requirements. Reuse evidence for behavior already covered. Never manufacture a failure or weaken assertions.
3. Stop testing at the last Green. No extra validation pass, unchanged tests, earlier tickets' tests, whole-file runs, integration tests, standalone refactoring or review. If a rule requires integration to observe, reserve that check for the final phase and identify it explicitly. If no meaningful unit boundary exists or the runner cannot isolate the cases, surface the gap before proceeding.
4. Check the diff for scope. Commit only the ticket's work on the shared branch. Return the ticket ID, commit SHA, changed interfaces, concise Red/Green evidence and any deferred integration checks. Leave ticket closure to the coordinator.

Throughout the run, filter output at the source while retaining exit codes and test counts. Keep passing summaries and relevant failure excerpts. If the same failure recurs without new diagnostic evidence, stop and report the blocker in chat. Never widen the test selection to get past a failure.

## Finish once on the integration branch

1. **Review.** After all ticket commits, invoke `$code-review` once with the original base, combined changes and spec. Fix confirmed in-scope defects and commit fixes separately. Include affected interactions in the final selection. Skip extra unit runs, unrelated findings and discretionary refactors.
2. **Integration.** Use the cumulative diff from the original base through review fixes, affected callers and deferred checks to select only interactions changed by this spec. Include directly affected consumers of changed contracts. Add missing focused integration cases using existing infrastructure when needed. Run the selected cases as one final batch. Never run project-wide integration tests or the full suite. If selection is impossible, setup is missing or no relevant interaction exists, explain what remains unverified. Never claim a skipped test passed.
3. **Failures.** Fix in-scope failures, commit fixes and rerun only failed cases and those directly affected by the fix. Keep the original batch bounded. Leave unresolved work open.
4. **Close.** Once required checks pass, the coordinator commits any remaining integration test changes and updates ticket status according to the configured tracker within granted permissions. Leave the integration branch in place. No push, PR or merge back. Summarize the branch, commits, review fixes, selected tests, results and any gaps in the current session only. Write no report file.

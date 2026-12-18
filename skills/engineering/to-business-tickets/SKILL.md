---
name: to-business-tickets
description: Turn a spec, plan or conversation into a small set of business capabilities for sequential implementation. Use to agree on ticket boundaries and order before publishing to the configured tracker.
disable-model-invocation: true
---

# To Business Tickets

Use the supplied spec (including `$to-spec` output), plan or conversation. Read relevant issue comments, project vocabulary, ADRs and tracker conventions. Resolve only gaps that change the breakdown.

## Group by business capability

Start with the fewest tickets that let someone accept each distinct business outcome. One ticket can cover several stories. Keep its normal path, exceptions, permissions and validation together across all affected layers. Record each observable rule as an acceptance criterion. Keep technical preparation with the first capability that needs it.

Before splitting a large capability, compare the context each part needs. Use targeted symbol searches and existing tests to check your boundaries.

- Keep rules together when they depend on the same invariant, interface or code. Splitting them makes the next worker learn the same things again.
- Split when a subflow can be accepted independently **and** needs substantially different code or decisions. Put genuine prerequisites first. Never split solely by layer, file count, project count or a ticket quota.
- If tightly coupled rules still cannot fit in one fresh context, show the constraint and propose a smaller business boundary for approval. Preserve every criterion.

For example, coupon eligibility, expiry and duplicate claims can share one claim ticket. Applying a coupon at checkout can stand alone when it needs the pricing rules and can be verified independently.

## Agree on the sequence

Propose a numbered list with each outcome, acceptance criteria, real blockers and a brief reason for any contested split. Check coverage against the spec. Give each ticket a stable sequence number, even when two tickets are independent. Order alone creates no dependency.

Carry forward the spec's agreed unit-test interfaces. Where missing, propose the narrowest public unit boundary and explain what it misses. Flag interactions that need final integration testing. Confirm the breakdown, order and any new test boundaries with the user before publishing.

## Publish and stop

Use the project's configured tracker. If unclear, ask where tickets belong. Respect authorization for external writes. Give each ticket enough information for a fresh worker to locate only its part of the spec.

```md
# <NN> <Business outcome>
Spec: <source and relevant sections or story IDs>
Blocked by: <actual ticket references or none>
What to build: <observable outcome and essential decisions>
Unit tests: <agreed public interface>
Final integration: <affected interaction, if any>

- [ ] <Acceptance criterion>
```

For conversation-only input, include the necessary rules inline. Avoid duplicating the full spec or prescribing files.

- **Local** — Write one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md` in approved order. Add `Status: ready-for-agent` below the title, using the project's equivalent when configured.
- **Remote** — Create issues in order with the number in the title. Link to the parent spec when supported. Use native blocking links where available, otherwise reference blocker IDs in the body. Apply the project's ready label. Leave the parent open.

Return the ordered references in chat for `$implement-spec-sequentially`. Stop before implementation.

---
name: refactor
description: Plan or carry out a refactor. Test changed behavior first and compare preserved behavior before and after within the agreed verification scope.
disable-model-invocation: true
---
# Refactor

1. **Classify** the request against the current code. Read the code in scope and its callers, then decide:

   - **Behavior-preserving**: every observable result stays the same (return values, errors, side effects, public interfaces, stored data). Only the structure changes. Follow [`references/preserve.md`](references/preserve.md).
   - **Behavior-changing**: any observable result differs. Follow [`references/change.md`](references/change.md). It is **breaking** when an existing caller, stored data, or public contract stops working as it did.

   When the request mixes both, split it into two passes: the behavior-preserving pass first, then the behavior change on top of it. When the code cannot settle the classification, ask the user. Tell the user the classification and the evidence for it before planning.
2. **Plan.** Present the plan in the conversation. Save it to `.refactor/<refactor-slug>/plan.md` only when authorized to write a plan file.

   - Goal: the observable result. For a behavior-preserving pass, "behavior unchanged" plus the target structure.
   - Scope: what changes, and what stays untouched.
   - Test coverage: existing tests, which cases may run, and any gaps.
   - Steps: the smallest steps you can make, each leaving the code working.

   For a breaking change, list every affected caller and contract and obtain approval of the plan before changing code. If the user asked only for a plan, stay read-only unless they requested a file, and stop after presenting the plan. Approval of a plan alone does not authorize implementation.
3. **Execute** the requested changes using the applicable path above. If the code reveals a new decision or a change in scope, resolve it with the user before proceeding with the affected steps.

   By default, run only the individual unit tests added or changed for this task. Run existing unchanged tests, whole files or suites, or broader checks only to the extent the user explicitly requests. If the runner cannot isolate the cases, report the gap without expanding the run.
4. **Review** your diff against the plan and the review focus in the path file. Use `$code-review` only on explicit request, passing along the plan and scope limits. Fix in-scope defects and report unrelated findings separately.
5. **Report** the classification, steps completed, deviations, review findings, exact test commands and results, and any behavior left unverified.

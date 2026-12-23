# From two revisions to a review

[Semdiff](../README.md) / Architecture proposal

For a named decision in two Git revisions, which inputs produce a different result? If the team supplied a [change contract](change-contracts.md), does the proposed revision deliver exactly the requested outcomes?

The first implementation should be local and deterministic. A coding agent can help prepare the inputs and use the findings. A reviewer should be able to reproduce them without access to that agent or its conversation.

## Proposed interface

These commands sketch the interface. No executable ships yet.

```sh
semdiff compare main HEAD --scope renewal.yml
semdiff verify main HEAD --contract renewal.yml --out review.json
semdiff replay review.json --case missing-1
```

`compare` reads the scope section alone and reports observed differences. `verify` also reads the rules and evaluates intent. `replay` repeats one recorded case against the pinned revisions and checks that the observations still match. Both comparison commands should support a human-readable summary and a versioned JSON report.

Use the two specified commits directly. Resolve branch names once at the start and print the resulting IDs. If a team wants the common ancestor of a feature branch and its target, it can pass that commit explicitly. A claim about the branch alone does not cover the eventual merge result.

## Components and responsibilities

```text
                  Declared inputs
                   /            \
            Base revision    Proposed revision
                   \            /
                Paired observations
                  /              \
          Compare results    Verify against rules
                  \              /
                 Classified cases
                        |
               Checked explanations
                        |
               Text and JSON reports
```

### 1. Plan the comparison

The planner resolves the targets, validates the input domain, computes its size and displays the observation boundary. Pick one stable business decision such as a renewal discount. A helper that changes internally may leave the returned discount untouched.

Initially support a single Python module with top-level, deterministic functions. Accept a small subset covering the worked example, including annotated scalar arguments, literals, comparisons, Boolean operations, conditionals and scalar returns. Reject unsupported constructs explicitly. Module initialization, imports, ambient state, I/O, decorators and changed argument layouts are outside the first scope.

If a function moves or its signature changes, report that the targets could not be aligned. Later versions could accept an explicit mapping reviewed alongside the contract. Silent guesses can make unrelated code appear equivalent.

### 2. Collect comparable observations

Enumerate declared inputs in a stable order. Run the same values through each implementation in separate workers using the same pinned Python runtime. Use the actual functions for the return values. Evaluate the contract in the checker, outside both workers.

Run each case again in fresh state to detect unstable outputs. Record observations, input types and failures. An exception, timeout, inconsistent result or invalid return type leaves that case unresolved in the first version. Keep earlier findings when a budget expires and account for every skipped input.

Treat candidate code as untrusted. Use disposable execution environments with read-only snapshots, no network or inherited credentials, and limits on time, memory and output. A syntax filter or a Python subprocess alone cannot provide isolation. The first prototype should run only trusted fixtures until an isolation boundary is available. CI must take its checker and approval policy from a trusted source independent of the patch.

### 3. Evaluate the change

For comparison, check equality of each pair. For verification, compute the expected result from the contract and the base value. Apply the [classification table](change-contracts.md#how-to-classify-one-input) even to pairs that agree. Keep separate counts for observations, findings and unresolved cases.

A future symbolic backend could search larger domains for counterexamples. Replay a candidate counterexample against both revisions before calling it an observed difference. A proof about a translation supports a claim about that model. Extending it to the implementation requires justification that the translation preserves the relevant semantics. A search timeout cannot establish equivalence.

### 4. Check the explanation itself

Summaries have a failure mode of their own. An agent could correctly identify a failing monthly subscription and then report that **all** monthly subscriptions are affected.

For a complete finite domain, group records by finding and observed values. Start with exact cases. Merge adjacent integer values only when all other conditions and outcomes agree. Drop a field only when every value of that field in scope has the same result for the remaining conditions. Use a stable field order and prefer a short, readable description over an elaborate expression.

Expand each proposed group back into input cases. Check both directions before displaying it as exact.

- Every input described by the group has the stated finding and outcomes.
- Every case the group claims to summarize is covered. Across the report, the groups form a disjoint cover of the classified inputs.

Render exact claims from the checked conditions using fixed templates. Free-form agent commentary must stay separate from the checked report. If either check fails, fall back to individual examples and counts. For incomplete searches, describe observations without generalizing over unexplored inputs. Always show the domain next to an exact claim.

In the [renewal example](renewal.md), “monthly plans in Norway from month 25 through 36” passes this check for the unexpected discount. Dropping “in Norway” fails on month 25 in Sweden. Dropping the lower bound fails on month 24 in Norway. These nearby cases also explain why each condition matters.

### 5. Publish evidence a reviewer can replay

The report is the source for the CLI, a future PR comment and agent integrations. Store the format version, resolved commits, target, exact scope and rules, approval reference if supplied, runtime and checker versions, budgets, coverage, findings, unresolved reasons and replay inputs. A replay must reject changed artifacts or report that the original environment is unavailable.

This illustrative JSON fragment shows one finding and the run totals. The complete report would include the other groups and the run metadata above.

```json
{
  "mode": "verify",
  "verdict": "mismatch",
  "coverage": {"declared": 148, "classified": 148, "unresolved": 0},
  "counts": {"preserved": 123, "applied": 12, "missing": 1, "unexpected": 12, "incorrect": 0},
  "example": {
    "id": "missing-1",
    "kind": "missing",
    "rule": "norwegian-annual-renewal",
    "input": {"market": "NO", "plan": "annual", "months": 24},
    "observable": "return",
    "unit": "percent",
    "base": 5,
    "expected": 10,
    "candidate": 5,
    "evidence": "reproduced"
  }
}
```

The same record should lead to a short review comment like this one.

> **Annual plans in Norway miss the increase at exactly 24 months.**
> Both versions return 5%. The approved rule requires 10%. At 25 months the proposed version correctly returns 10%.
>
> This finding covers one of 148 checked combinations across Norway and Sweden, annual and monthly plans, and 0–36 completed months. Only the returned discount was checked.
>
> Replay with `semdiff replay review.json --case missing-1`.

Make the precise rule, comparison case and underlying observations available alongside the comment. Human reviewers decide whether to fix the patch, revise the requirement or accept a limitation.

## What agents can contribute

| Before a change | During implementation | During review |
| --- | --- | --- |
| Identify decision points, draft rules and ask about ambiguous boundaries. | Run the checker, replay failures and propose a patch or a regression test. | Explain the checked groups, point to the requirement and list unresolved questions. |

A changed contract or scope needs fresh review. The authoring agent must have no way to silently narrow the checked domain, approve its own inferred rule or rewrite evidence. A local run may use a draft contract if the report clearly labels it as a draft. In CI, bind approval to the reviewed scope, rules and baseline, and rerun verification on each new candidate.

## Limits on claims

Finite enumeration grows with the product of the input sizes. Show that cost before running. A complete run over 148 combinations is useful precisely because the reader can inspect the boundary. If the team asks for a larger scope than the budget permits, expose the gap. Never silently shrink the domain.

Production data is unnecessary for the first version. A future impact report could evaluate checked conditions against a dated snapshot inside the customer’s environment. Keep observed counts, estimated impact and synthetic case counts separate. A rule affecting 12 out of 148 synthetic inputs tells us nothing about its share of revenue.

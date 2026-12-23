# From two revisions to a review

[Semdiff](../README.md) / Architecture proposal

For a named decision in two Git revisions, which inputs produce a different result? If the team supplied a [change contract](change-contracts.md), does the proposed revision deliver exactly the requested outcomes?

Semdiff is a local, solver-backed computational engine with a CLI and structured report that existing coding agents can operate. Its core must not delegate claims of equivalence or exact affected conditions to a language model. The agent can prepare the scope and contract, interpret findings and suggest fixes. The engine must independently analyze and check those findings.

The first development step is exhaustive comparison on small inputs as a reference implementation. The first differentiated release must also support [symbolic analysis](symbolic-analysis.md): characterize differences and verify summaries over domains that cannot feasibly be enumerated. An engine confined to executing example tests and asking an agent to summarize them would not justify a standalone project.

## Engine choice

Use a deterministic Python frontend and a small typed IR backed by Z3's Python API for the first release. Our R&D is source-to-formula correspondence, relational classification, verified characterization and review evidence. Reuse a solver; do not build one. CrossHair is an optional witness source and benchmark, while SymDiff/Boogie is an important candidate for more advanced relational analysis. See [engine implementation](engine-implementation.md) for the adoption decisions, module layout and integration boundaries.

The checker must preserve the same evidence semantics across backends. A model-checking result for a stateful abstraction would have a different trust boundary from an exact translation of restricted Python.

## Proposed interface

These commands sketch the interface. No executable ships yet.

```sh
semdiff compare main HEAD --scope renewal.yml
semdiff verify main HEAD --contract renewal.yml --out review.json
semdiff replay review.json --case missing-1
semdiff check-evidence review.json
```

`compare` reads the scope section alone and reports observed differences. `verify` also reads the rules and evaluates intent. `replay` repeats one recorded case against the pinned revisions and checks that the observations still match. `check-evidence` validates artifact identity and reruns recorded mathematical obligations independently of an agent, using the declared trusted frontend and solver. It must distinguish a rerun of an obligation from a separately verified proof certificate. Both comparison commands should support a human-readable summary and a versioned JSON report. The selected analysis backend, trusted semantic subset, checked domain and any limits must be explicit.

Use the two specified commits directly. Resolve branch names once at the start and print the resulting IDs. If a team wants the common ancestor of a feature branch and its target, it can pass that commit explicitly. A claim about the branch alone does not cover the eventual merge result.

## Components and responsibilities

```text
        Scope and optional approved contract
                        |
          Base revision + Proposed revision
                        |
            Validated program translation
                        |
          Symbolic comparison / rule checking
                 /                  \
       Solver-checked regions    Concrete replay
                 \                  /
                 Checked evidence
                        |
               Text and JSON reports
```

### 1. Plan the comparison

The planner resolves the targets, validates the input domain, computes its size and displays the observation boundary. Pick one stable business decision such as a renewal discount. A helper that changes internally may leave the returned discount untouched.

Initially support a single Python module with top-level, deterministic functions. Accept a small subset covering the worked examples, including annotated scalar arguments, literals, exact integer addition and subtraction, comparisons, Boolean operations, conditionals and scalar returns. Strings initially represent finite enumerated choices with equality tests. Reject unsupported constructs explicitly. Module initialization, imports, ambient state, I/O, decorators and changed argument layouts are outside the first scope.

If a function moves or its signature changes, report that the targets could not be aligned. Later versions could accept an explicit mapping reviewed alongside the contract. Silent guesses can make unrelated code appear equivalent.

### 2. Collect comparable observations

For the reference backend, enumerate small declared domains in a stable order. For the symbolic backend, execute only selected witnesses, boundary cases and validation fixtures. Run the same concrete values through each implementation in separate workers using the same pinned Python runtime. Use the actual functions for the return values. Evaluate the contract in the checker, outside both workers.

Run each selected concrete case again in fresh state to detect unstable outputs. Record observations, input types and failures. An exception, timeout, inconsistent result or invalid return type leaves that case unresolved in the first version. Keep earlier findings when a budget expires and account for every skipped input.

Treat candidate code as untrusted. Use disposable execution environments with read-only snapshots, no network or inherited credentials, and limits on time, memory and output. A syntax filter or a Python subprocess alone cannot provide isolation. The first prototype should run only trusted fixtures until an isolation boundary is available. CI must take its checker and approval policy from a trusted source independent of the patch.

### 3. Evaluate the change

For comparison, compute the relation between base and candidate outputs. For verification, compute the expected result from the contract and base value. Apply the [classification table](change-contracts.md#how-to-classify-one-input) even when the two outputs agree. The reference implementation evaluates individual inputs. The main engine constructs symbolic predicates representing entire sets of inputs for each classification.

Translate supported source constructs deterministically into expressions with faithful language semantics. Use an SMT solver to check reachability, obtain witnesses, establish empty difference regions and verify candidate summaries. Do not use an agent-generated approximation as the basis for a proof. See the [symbolic analysis design](symbolic-analysis.md) for the translation boundary, proof obligations and a large-domain acceptance fixture.

Replay solver witnesses against both actual revisions before calling them observed differences. A proof about an abstraction supports a claim about that abstraction. Extending it to the implementation requires justified correspondence between model and source. A solver timeout cannot establish equivalence.

### 4. Check the explanation itself

Summaries have a failure mode of their own. An agent could correctly identify a failing monthly subscription and then report that **all** monthly subscriptions are affected.

For a complete finite domain, group records by finding and observed values. Start with exact cases. Merge adjacent integer values only when all other conditions and outcomes agree. Drop a field only when every value of that field in scope has the same result for the remaining conditions. Use a stable field order and prefer a short, readable description over an elaborate expression.

Expand each proposed group back into input cases. Check both directions before displaying it as exact.

- Every input described by the group has the stated finding and outcomes.
- Every case the group claims to summarize is covered. Across the report, the groups form a disjoint cover of the classified inputs.

For large domains, replace expansion by solver-checked equivalence between each proposed summary predicate and the corresponding symbolic region, including the reported output relation. Check for both false inclusions and omissions, disjointness and coverage of all classified regions. A candidate summary is a hypothesis until these obligations are discharged. If a simpler summary cannot be established, retain the exact symbolic expression or report the limitation.

Render exact claims from the checked conditions using fixed templates. Free-form agent commentary must stay separate from the checked report. If either check fails, fall back to individual examples and counts. For incomplete searches, report only checked regions and concrete observations, and identify the unresolved region or the limit on coverage. Always show the domain next to an exact claim.

In the [renewal example](renewal.md), “monthly plans in Norway from month 25 through 36” passes this check for the unexpected discount. Dropping “in Norway” fails on month 25 in Sweden. Dropping the lower bound fails on month 24 in Norway. These nearby cases also explain why each condition matters.

### 5. Publish evidence a reviewer can replay

The report is the source for the CLI, a future PR comment and agent integrations. Store the format version, resolved commits, target, exact scope and rules, approval reference if supplied, runtime and checker versions, budgets, coverage, findings, unresolved reasons and replay inputs. A replay must reject changed artifacts or report that the original environment is unavailable. For symbolic results, additionally retain the translated expressions, solver inputs and results, model-to-source correspondence information, and summary-check obligations. Record solver version and settings, and provide a way to rerun them independently. Report the trusted components instead of implying that every solver result is a standalone proof certificate. The format should represent regions and output relations, with counts optional when exact counting is unavailable.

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

Finite enumeration grows with the product of the input sizes. Show that cost before running. Use symbolic analysis for large supported domains. Solver cost depends on the expressions and can also be prohibitive. When either analysis exceeds its budget, retain confirmed differences and explain the unresolved scope. Never silently shrink the domain. Distinguish solver-established region properties from replayed examples and finite exhaustive checks. Do not infer frequency or exact cardinality from solver satisfiability.

Production data is unnecessary for the first version. A future impact report could evaluate checked conditions against a dated snapshot inside the customer’s environment. Keep observed counts, estimated impact and synthetic case counts separate. A rule affecting 12 out of 148 synthetic inputs tells us nothing about its share of revenue.

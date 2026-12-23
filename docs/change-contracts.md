# Change contracts

[Semdiff](../README.md) / Design proposal

A change contract answers two questions for a reviewer. **Which results should change, and what should they become?** For everything else in scope, the previous version supplies the expected result. A team can specify one change without rewriting years of business rules.

## From a specification to a check

Use the project’s existing specification as the source of intent. A person or agent can propose a contract from a requirement, an issue or a conversation. Keep a reference to the source and show the reviewer a few cases that would distinguish plausible interpretations. Resolve any disagreement before using the contract to judge the code.

For example, “after two years” could mean month 24 or month 25. The single annual renewal at month 24 distinguishes the two interpretations. A test at month 30 would pass under either interpretation.

Three decisions belong to the reviewer.

1. **Scope.** Which function, inputs, outputs and units matter? What can the checker leave out?
2. **Effect.** What result is required in each affected case? Does every other observed result have to stay the same?
3. **Authority.** Which specification revision and contract did the team accept? An inferred rule remains a proposal until reviewed.

A team may start by exploring two versions without a contract. That can reveal undocumented behavior. If a reviewer later turns a finding into a requirement, record that decision separately and rerun verification. Deriving a rule from the patch and automatically accepting it would let the patch define its own success.

## Renewal contract

The following is a proposed file format for the [worked example](renewal.md). In a real project, both revisions would expose the same function in `pricing.py`. The example names its two implementations `before` and `proposed` so you can run them together.

```yaml
version: 1
id: renewal-loyalty
source: "Renewal policy, decision 4, revision 2"
scope:
  target: "pricing.py:renewal_discount_pct"
  inputs:
    market: {values: ["NO", "SE"]}
    plan: {values: ["annual", "monthly"]}
    months: {min: 0, max: 36}
  observe:
    return: {type: integer, unit: percent}
rules:
  - id: norwegian-annual-renewal
    when:
      market: {eq: "NO"}
      plan: {eq: "annual"}
      months: {gte: 24}
    expect: {equals: 10}
otherwise: preserve
```

The source reference here is fictional. A real run should record a stable reference to the reviewed requirement and the exact contract content. The YAML contains no executable code. Its predicates and expected values must be translatable by the engine into symbolic constraints as well as evaluable on concrete inputs. This allows an approved change to be checked across a whole supported domain without creating one test per input.

### Symbolic compilation

Validate and normalize the contract into the same typed expression representation used by the source frontend. Lower the input declarations to D, each rule's conditions to a predicate, and each expected value to a typed constant. After checking rule reachability and disjointness under D, create E as a nested conditional expression that chooses the matching rule's constant or B by default. Keep the concrete interpreter separate enough to exercise the compiler against an independent oracle. Use Z3 to validate the predicates and compute classification regions; see the [symbolic algorithm](symbolic-analysis.md#first-implementation-algorithm).

### Reading the format

| Part | Proposed meaning |
| --- | --- |
| `scope.target` | The same named, top-level function at the same path in each revision. |
| `inputs` | The Cartesian product of distinct listed values and inclusive integer ranges. Every combination must be valid for this decision. |
| `observe.return` | Compare one typed scalar return value exactly, in the declared unit. No implicit rounding, coercion or tolerance. |
| `rules[].when` | All conditions must hold. Omitted inputs are unrestricted within the domain. Start with equality and inclusive integer bounds (`eq`, `gte`, `lte`). |
| `rules[].expect` | Require an exact result for every matching input. A rule may match a case that already has the desired result. |
| `otherwise: preserve` | For every unmatched input, use the result from the base revision. |
| `rules: []` | With `otherwise: preserve`, check a behavior-preserving refactor. |

Reject duplicate keys, unknown fields, mismatched types, invalid ranges, duplicate rule IDs and missing inputs. Reject an empty domain, a rule that matches no inputs, or overlapping rules. Show a concrete overlap when possible. Rule order must never decide the result. For large domains, validate rule reachability and non-overlap using solver queries. An inconclusive solver result leaves contract validation unresolved. A domain that exceeds the analysis budget needs an explicit scope decision or an incomplete report.

These limits keep the first evaluator small enough to audit. A formula for a percentage of a price, currency conversion, date arithmetic and combinations of dependent inputs all require further design. A reviewer must be able to see what was left out.

## How to classify one input

Let `B` be the base result, `H` the candidate result, and `E` the result required by the contract. The contract applies to **every** input in scope, including inputs for which `B = H`. An enumeration backend checks inputs individually. The symbolic backend constructs a predicate for each classification and checks the resulting regions mathematically.

| Condition | Classification | Meaning |
| --- | --- | --- |
| `H = E = B` | `preserved` | The old result was required and was kept. |
| `H = E` and `E ≠ B` | `applied` | The requested change happened. |
| `H = B` and `E ≠ B` | `missing` | A required change never happened. |
| `E = B` and `H ≠ B` | `unexpected` | A result that should have stayed the same changed. |
| `B`, `H` and `E` all differ | `incorrect` | The result changed to the wrong value. |

These cases are mutually exclusive for three valid, comparable observations. A missing observation, unstable replay or unsupported value leaves the input **unresolved**. Never treat two missing observations as equal.

In comparison mode there is no `E`. Record only `changed`, `unchanged` or `unresolved`. Calling an observed difference a regression requires a decision about intent.

## What a verdict covers

- **Mismatch** requires at least one reproducible missing, unexpected or incorrect result. Keep that finding even if other cases remain unresolved.
- **Match within scope** requires a valid contract, complete coverage of the declared domain and zero mismatches. This may be established by finite exhaustive checking or by a solver-backed proof of an empty mismatch region over the entire declared domain, using a justified translation of the relevant source semantics.
- **Inconclusive** means no confirmed mismatch was found and some required evidence is missing. Include the reason and remaining scope.
- **Invalid request** means the contract, revision or target cannot be interpreted. There is no behavioral verdict.

Always report coverage separately, including whether it was established symbolically or by exhaustive execution. A satisfiable predicate identifies a non-empty region in the model. Replay witnesses and distinguish checked region characterizations from concrete observations. See [symbolic analysis](symbolic-analysis.md). A mismatch can have complete or partial coverage. A run with no contract can report a difference or equality within scope, but it has no verdict about intent.

## How a contract ages

The preservation rule is relative to a specific baseline. On merge, retain the reviewed contract, both commit IDs and the evidence for that decision. If a policy should survive future edits, turn its lasting requirement into a separate invariant or regression test. Reapplying every historical change to each new baseline could apply a discount twice.

An existing defect outside the requested change can consequently be preserved. That is a reason to maintain independent requirements about correctness alongside change contracts.

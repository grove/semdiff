# Symbolic analysis

[Semdiff](../README.md) / Design proposal

Semdiff's essential technical capability is to derive and verify descriptions of behavioral differences over input spaces that are too large for individual test execution. The [enumeration example](renewal.md) establishes the comparison semantics and serves as a reference oracle. It is not the intended limit of the engine.

## What the engine computes

Given a declared domain D, two program versions B and H, and an optional expected result E defined by a reviewed change contract, construct expressions for their observable results as functions of the same input x.

The central comparison is the set of inputs satisfying:

```text
D(x) and B(x) != H(x)
```

For a contract, construct the five classification predicates from the [change-contract semantics](change-contracts.md#how-to-classify-one-input). In particular, a missing change satisfies both B(x) = H(x) and E(x) != H(x). Running a test only when a diff is observed cannot find that class of error.

The engine should return checked descriptions of these sets, the relationships between the outputs within them, and representative witnesses. The solver can find an input satisfying a condition or establish that no such input exists in the supported domain. The goal goes beyond finding one difference: produce a characterization of its extent, or state precisely which parts remain unresolved.

## Initial semantic boundary

Begin with deterministic, total Python functions in a strictly checked subset:

- Typed integer, Boolean and finite enumerated inputs.
- Integer literals, addition, subtraction, comparisons, Boolean conditions and conditional control flow.
- Single scalar returns, with exact integer semantics (Python integers do not wrap).

Translate the validated source syntax deterministically into a small typed intermediate representation and then into solver constraints. A branch can be represented as an if-then-else expression; conditions can be checked for satisfiability without enumerating every value. Restrict or reject constructs whose semantics are not implemented, including implicit type conversions, exceptions, loops, recursion, external calls, floating point and mutation. Validate totality in scope before asserting a complete characterization.

Use an SMT solver such as Z3 for the initial integer/Boolean fragment. This is a proposed backend choice, not a requirement to write a new solver. The reusable value lies in relating actual revisions, compiling reviewed contracts, producing exact behavioral descriptions and checking their correspondence with the source and evidence.

Do not rely on an LLM to translate source into a formula that the checker silently treats as exact. Test the deterministic translator against exhaustive small-domain oracles and concrete execution, review its semantics, and explicitly record the trusted translation and solver assumptions. A proof about a generated model alone is not a proof about the source; replaying a few inputs alone cannot establish translation fidelity.

## From formulas to understandable changes

A formula can establish a difference region without being readable. Derive simpler candidate descriptions from branch conditions and existing program or contract predicates. An agent may suggest alternative descriptions, but the engine checks them.

For a proposed region R and corresponding exact classification predicate P, use the solver to establish that neither of these is satisfiable:

```text
D and R and not P     # No extra inputs in the summary
D and P and not R     # No omitted inputs in the summary
```

For reports with several groups, check that they cover the specified classification regions without overlap and that stated output relations hold within each group. Check that the classifications cover the supported domain, and test each asserted-empty region for unsatisfiability. A satisfiable discrepancy provides a witness to reject the explanation. A timeout or unknown result leaves the proposed description unverified; retain the exact checked expression if available or report only independently supported findings.

A readable sentence is rendered from the checked predicate and output relation using deterministic templates. The agent can provide additional commentary separately. Keep the mathematical predicate, referenced source, solver obligations and replayable examples with the report. A different agent or human should be able to rerun the evidence without trusting the original agent's explanation.

For a verified source translation, successful solver obligations establish the scoped mathematical claim, conditional on the trusted translator and solver. Record the exact constraints, solver version, settings and outcomes. Support independent reruns; when proof certificates are available, explore checking them separately. Do not promise portable certificates for every solver theory.

## Acceptance example

A team wants to lower the threshold for free shipping from 5,000 cents to 4,000 cents of merchandise. Before, a fixed fee of 500 cents applied below 5,000 cents. The candidate mistakenly uses the merchandise subtotal plus quoted shipping cost to determine eligibility.

Both inputs are independent integers from 0 through 1,000,000 cents. There are **1,000,002,000,001 possible input pairs**. The quoted shipping cost is an input used in the eligibility logic; the returned flat fee is the output under review.

```python
def before(subtotal: int, quoted_shipping: int) -> int:
    return 500 if subtotal < 5000 else 0


def proposed(subtotal: int, quoted_shipping: int) -> int:
    return 500 if subtotal + quoted_shipping < 4000 else 0


def required(subtotal: int, quoted_shipping: int) -> int:
    return 500 if subtotal < 4000 else 0
```

The required function represents the independently reviewed contract in this fixture. The production checker should derive the expected expression from the approved contract and base implementation. A full executable Semdiff CLI does not exist yet.

For verification, the expected exact regions are as follows, intersected with the declared domain:

| Classification | Condition | Before → required → proposed |
| --- | --- | --- |
| Applied | 4,000 ≤ subtotal < 5,000 | 500 → 0 → 0 |
| Unexpected | subtotal < 4,000 and subtotal + quoted_shipping ≥ 4,000 | 500 → 500 → 0 |
| Preserved | subtotal ≥ 5,000, or subtotal + quoted_shipping < 4,000 | 0 → 0 → 0, or 500 → 500 → 500 respectively |
| Missing | Empty | — |
| Incorrect | Empty | — |

A concrete witness at (subtotal=3,900, quoted_shipping=100) returns 500 before and 0 after, despite the contract requiring 500. Changing only quoted_shipping to 99 gives a preserved case. The engine should show why the boundary matters.

The engine must discover the unexpected region from the source and contract, not receive that region as a hint. Demonstrate that the characterization is exact, including the empty regions, without iterating over all input pairs. Verify that a deliberately broadened or narrowed explanation is rejected. Replacing the candidate condition with `subtotal < 4000` should establish full agreement with intent symbolically. The formulas in this table are the design's reference answers, not measured output from an implemented backend.

## Success criterion

A useful coding agent could derive these inequalities by inspection and even write a one-off solver script. The technical challenge is making this capability systematic, reusable and independently checkable for unseen supported functions, without the agent having to invent a proof workflow for each PR. Evaluate the engine with the [development and evaluation plan](roadmap.md).

Exact characterization is not guaranteed for arbitrary programs. Unsupported semantics, complex constraints or solver limits must remain visible. The initial scope is deliberately narrow so that checked results can be trusted before expanding language support.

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

Use Z3 via its Python API for the initial integer/Boolean fragment, as specified in [engine implementation](engine-implementation.md). Use quantifier-free linear integer arithmetic (QF_LIA) with Boolean conditions and finite enums encoded as bounded integer tags. This is a proposed implementation decision, not a requirement to write a new solver. The reusable value lies in relating actual revisions, compiling reviewed contracts, producing exact behavioral descriptions and checking their correspondence with the source and evidence.

Do not rely on an LLM to translate source into a formula that the checker silently treats as exact. Test the deterministic translator against exhaustive small-domain oracles and concrete execution, review its semantics, and explicitly record the trusted translation and solver assumptions. A proof about a generated model alone is not a proof about the source; replaying a few inputs alone cannot establish translation fidelity.

## First implementation algorithm

### 1. Parse and validate a small grammar

Use Python's `ast.parse` on each revision's source bytes. Require the same named function and a reviewed scope that supplies the exact parameter domains and return type. Type annotations alone do not enforce Python runtime types. Validate the declared types and restrict the actual supported values to built-in integers, Booleans and finite enumerated strings.

Start with a single function, positional scalar parameters, `return`, `if`/`else`, conditional expressions, literals and name references. Support exact integer addition/subtraction and integer comparisons; enum equality and inequality; and Boolean-only `and`, `or`, `not`. Initially reject mixed Boolean/integer operations, truthiness coercions, chained comparisons, calls, arbitrary assignments, defaults, decorators, annotations with executable expressions, and other unsupported nodes. Allow only a constrained module enclosing the target; no module initialization or imports. Check that all reachable paths return a value of the declared type.

Build a typed expression DAG with stable source references. Compile finite enumerations with a shared codebook and explicit domain constraints; decode witnesses to the original values. Lower only the grammar with implemented semantics. If source or target identity is uncertain, stop symbolic verification and report the limitation.

### 2. Symbolically execute the validated IR

Represent each parameter as a symbolic variable shared by both versions. Traverse the function's branches while carrying a path condition. Split at a conditional into the condition and its negation. At each return, record the path predicate, typed return expression and source provenance. Drop infeasible paths only after an UNSAT check within D. A bounded or interrupted traversal cannot establish complete coverage.

For the supported pure, acyclic fragment, combine reachable returns into an if-then-else expression for each version. Check that path predicates cover the declared domain and are disjoint, and that return types agree. Use a shared DAG or equivalent compact representation to avoid unnecessary expansion. The reference backend interprets the same domain concretely and compares with actual trusted Python functions.

### 3. Construct relational obligations

Let B and H be the resulting return expressions. Compile the independently validated contract into E as a conditional expression with B as the default. Do not infer E from H.

For comparison, ask Z3 about `D and (B != H)` and its complement. For verification, construct the five predicates directly from the classification table. Check partition disjointness and coverage under D, including empty-region checks. A SAT query gives a witness; UNSAT establishes that a region is empty under the modeled semantics. UNKNOWN is inconclusive. Keep the exact expressions even when simplified prose has not yet been obtained.

For a complete verified model, a single UNSAT query on `D and (H != E)` establishes agreement within scope. It does not require checking one input at a time. If translation is incomplete, mark uncovered cases unknown and never use a partial output expression to prove a global property.

### 4. Characterize the regions

For v0, intersect the reachable path predicates of the old function, new function and (if present) contract. Use solver checks to prune infeasible intersections. Refine the resulting cells by relevant output equality predicates, since two affine output expressions may agree only on part of a cell. Each feasible cell now carries its classification and expressions for the old, expected and new results.

Group cells by classification and by a common output relation, retaining separate groups if their effects differ. Construct a disjunction of their cell predicates. Derive readable candidates by normalizing affine inequalities, removing redundant constraints, combining adjacent intervals, and simplifying Boolean combinations of shared branch predicates. Use source and contract names and units, not raw solver-generated names.

Use incremental solver queries with a fixed domain assertion. Check candidate summaries against the corresponding original predicates before accepting them. For example, if removing a condition creates a satisfiable symmetric difference, retain the condition. Do not promise globally minimal formulas. Report the exact verified expression if no compact form can be established.

Branch products can be exponential even when the input domain is compact. Impose explicit path, region, query and time budgets. Retain verified information if the budget expires; later investigate shared symbolic execution and mutual summaries from SymDiff. The size of the input space alone is not a runtime guarantee.

### 5. Validate witnesses and produce checked evidence

For each non-empty reported difference region, obtain a concrete model, decode it, and replay against both pinned source revisions. Evaluate the approved contract separately. A failed replay invalidates the relevant source claim and requires investigation of the translator or observation boundary; never discard it as noise to retain a proof. For supported trusted fixtures, also sample boundary and interior values as translator checks. These tests support translation correctness but do not by themselves prove it.

Serialize the original checked predicates, obligations, outcomes, source hashes, witness inputs and concrete outputs. Return an independently rerunnable record and a deterministic reading of the checked regions. Preserve whether a result is solver-established under trusted semantics, exhaustively executed, observed, or unresolved.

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

## Initial solver experiment

We tested the shipping example with the installed Z3 library, using manually authored integer formulas for B, H and E. Z3 returned UNSAT for the symmetric differences between the proposed exact regions and their classification predicates, UNSAT for both missing and incorrect regions, SAT for the witness at (3900, 100), and UNSAT for the corrected candidate disagreeing with E. These checks did not enumerate the 1,000,002,000,001 input pairs.

The experiment used seven queries and took roughly 40 milliseconds of combined query time in that environment. This is a feasibility check for the underlying solver, not an engine benchmark. The source translation, automatic derivation of the candidate regions, evidence serialization and replay infrastructure remain to be implemented.

The next executable milestone should reproduce this result end-to-end from the function source and a reviewed contract, without manually supplying the known behavioral regions.

## Success criterion

A useful coding agent could derive these inequalities by inspection and even write a one-off solver script. The technical challenge is making this capability systematic, reusable and independently checkable for unseen supported functions, without the agent having to invent a proof workflow for each PR. Evaluate the engine with the [development and evaluation plan](roadmap.md).

Exact characterization is not guaranteed for arbitrary programs. Unsupported semantics, complex constraints or solver limits must remain visible. The initial scope is deliberately narrow so that checked results can be trusted before expanding language support.

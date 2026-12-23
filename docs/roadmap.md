# Development and evaluation plan

[Semdiff](../README.md) / Proposed milestones

**Can Semdiff compute and verify the conditions under which behavior changes, across domains too large to enumerate?** That is the technical test for a differentiated release. The first milestones establish a reference implementation and evidence format. They are necessary foundations, but an agent-generated enumeration script alone is not a sufficient product.

The standalone engine must pass the symbolic milestone below before it is treated as an MVP with distinctive computational value.

## Implementation sequence

Use the [engine implementation design](engine-implementation.md) as the technical baseline. The direct Z3 backend and typed Python frontend are the primary implementation, with CrossHair as a comparison baseline rather than a proof backend. Study SymDiff/Boogie in parallel with the prototype and defer integration until the evidence justifies it.

Prioritize the shortest end-to-end symbolic slice (parse two small pure functions, derive a changed region, verify the region and replay a witness). Implement the finite oracle alongside it. Do not spend the initial development cycle building extensive Git/CI infrastructure before proving the core technique works.

## 1. Establish a reliable comparison

Build a minimal Python package, scope validator, finite oracle and two-source runner for trusted fixtures. Pin the interpreter and Z3 dependency. Add two-revision resolution and replay after the first in-memory comparison works. Start with typed Python functions over finite lists of strings, booleans and bounded integers. Compare one scalar return value. Omit network services, databases, time, randomness and mutable state.

Exit criteria for the [renewal example](renewal.md) and nearby cases follow.

- The unmodified example produces 24 changed and 124 unchanged outcomes in comparison mode.
- Comparing the base to itself or to an equivalent refactor reports 148 unchanged outcomes.
- Replaying a case after either branch moves still uses the recorded commits.
- A moved target, ambiguous mapping or unsupported construct produces an explicit diagnostic. Coverage never silently disappears.
- Repeated runs yield the same findings in the same order. An unstable observation is marked unresolved.

## 2. Check intended changes

Implement the [contract evaluator](change-contracts.md) independently of the candidate. Offer a preview of the rule, scope, units and boundary cases. Give reviewers an explicit way to see revisions to that specification.

| Acceptance case | Required result |
| --- | --- |
| Original candidate | 12 applied, 1 missing, 12 unexpected, 123 preserved |
| Fixed candidate | 13 applied, 135 preserved |
| Correct eligibility, 8% instead of 10% | 13 incorrect, 135 preserved |
| Unmodified base checked against the new requirement | 13 missing, 135 preserved, despite zero changed outputs |
| Empty rule list and an equivalent refactor | 148 preserved |
| Two rules overlap or a rule can never match | Reject the contract and explain why |
| Run stops after finding a confirmed error | Keep the mismatch and mark coverage incomplete |
| Run stops before finding any error | Inconclusive |
| Candidate changes the scope to exclude month 24 | Show the scope change and invalidate the prior approval |

The CLI should produce a review summary and a structured report from one set of observations. A new reviewer should be able to reconstruct each finding without reading an agent transcript.

## 3. Deliver symbolic behavioral differencing

Implement the [symbolic analysis backend](symbolic-analysis.md#first-implementation-algorithm) for the supported typed Python subset. This is a core milestone, not a later optional extension. Build in this order:

| Slice | Implementation | Acceptance |
| --- | --- | --- |
| Translator | AST validation, typed IR, symbolic paths and return expressions | Each supported construct matches CPython on exhaustive small-domain cases; unsupported syntax fails explicitly. |
| Relational query | Shared inputs, domain, change-contract expression, Z3 adapter | SAT gives a replayable witness; UNSAT establishes conditional equivalence; UNKNOWN stays unknown. |
| Characterization | Path intersections, equality refinements, region normalization | Exact classifications match an independent exhaustive oracle on held-out small domains. |
| Verified rendering | Solver-checked summaries, output relations, witness provenance | Adding or omitting any relevant condition causes the incorrect summary to be rejected. |
| Evidence | Versioned bundle, serialized SMT-LIB and independent rerun | Rerun all reported obligations from pinned inputs and detect changed artifacts. |

Treat this order as a sequence of vertical slices, with tests and a runnable comparison throughout.

- Compile both revisions and the contract into faithful symbolic representations, with explicit unsupported-construct diagnostics.
- Compute the changed and unchanged regions and all verification classifications without enumerating the declared domain.
- Use the reference backend as an oracle on small domains. Generate supported functions and values with property-based tests, compare translated results with CPython, and shrink disagreements. Validate region claims against independently computed results, including held-out program pairs. Exercise exactly-at-boundary cases, negative integers, very large integers, nested branches and equivalent rewrites.
- Pass the [trillion-input shipping fixture](symbolic-analysis.md#acceptance-example) and additional unseen large-domain fixtures. Recover the qualifying conditions, replay witnesses, establish the empty regions, and establish agreement for a corrected candidate. Measure runtime and number of concrete executions to demonstrate that the procedure does not rely on input-space enumeration.
- Include an equivalent refactor with a large domain, a missing change with identical base and candidate outputs, and a wrong effect on the correct region.
- Preserve solver queries and results for independent reruns; a timeout, unsupported construct or unvalidated translation must not result in a claim of full equivalence.

Release gate: the symbolic backend must establish exact behavioral regions and verify scope and effect for previously unseen supported functions beyond feasible exhaustive testing. For the shipping fixture specifically, require automated derivation of all five classifications, including empty regions, with no exhaustive input enumeration. Explicitly instrument solver calls and concrete executions; set a proposed CI budget of under 10 seconds for that small fixture on its documented runner and under 100 concrete cases. These are initial targets, not observed performance. A tool that only generates plausible differences or more tests has not reached this goal.

## 4. Make explanations checkable

Implement grouping and the [checks for exact descriptions](architecture.md#4-check-the-explanation-itself), including solver-checked equivalence of summaries and symbolic classifications. Give every finding a representative input and, when possible, a nearby input that behaves differently.

Deliberately corrupt the summary in tests. Widen the market, move a boundary by one month, drop a case or introduce an overlap. The checker must reject every inaccurate summary and retain the underlying observations.

Add a read-only PR report once execution is isolated. Always show what the analysis excluded. Keep automated merge decisions out of the initial trial.

## 5. Evaluate with real reviewers

Collect pairs of revisions with permission from maintainers. Include deliberate policy changes, genuine refactors, fixes with unintended consequences and cases where requirements are ambiguous. Preserve what the author knew at the time. Hold subsequent fixes and incident notes back for evaluation.

Compare ordinary code review, a competent coding agent with a well-designed differential-testing skill (including access to conventional solvers and the ability to write analysis scripts), and the same agent with Semdiff. Give each the same scope, time budget and specification. Include held-out cases with very large domains and nontrivial conditions across multiple inputs. Assess whether the engine can systematically derive exact, verified regions with less per-change analysis work and more reproducible evidence than the agent alone. For a small finite subset, independently enumerate the outcomes to establish the reference answers.

Ask reviewers to identify the affected inputs, the intended effect, any discrepancy and the limits of the evidence. Record time to a correct decision, missed discrepancies, false alarms, misleading summaries, replay success, time spent preparing contracts and the fraction of changes the tool can actually handle. Include unsupported cases in that last measure.

Treat a false claim of complete agreement as a release blocker. If Semdiff cannot show a meaningful advantage over a strong coding-agent baseline on exact characterization, independently rerunnable evidence, and time spent on repeated comparisons, reconsider the standalone product. A skill may be the better form. If contract preparation takes longer than the review it replaces, revisit the workflow before adding more backends.

## Backends after the first release

- Benchmark CrossHair's witness discovery on the same corpus and optionally integrate it where it adds coverage. Its lack of a witness does not imply a proof.
- Evaluate SymDiff/Boogie and modular relational reasoning for interprocedural changes before inventing that machinery ourselves.
- Test compatible SMT-LIB obligations with cvc5, and evaluate independently checked proof certificates for the supported subset. A second solver does not validate the source translation on its own.
- Explore TLA+ product models for stateful differences and explicitly defined observations; see [verification like Specular](engine-implementation.md#verification-like-specular).

## Questions for later experiments

- **Broader symbolic semantics.** Can techniques for handling loops, collections, arithmetic beyond the initial fragment and shared code across revisions extend exact analysis without weakening its guarantees?
- **Business impact.** Can teams safely count affected records in their own environment and explain the assumptions behind projected totals?
- **Composed changes.** When two patches pass separately, do their approved outcomes still hold after merging? What should happen when the requirements themselves conflict?
- **Stateful decisions.** Which event sequences, stored values and external effects would reviewers need to observe before trusting a comparison?

These are research questions. The first release does not depend on solving them.

## Related work

Semdiff builds on established ideas. The product question is whether a reusable engine can make exact, checked descriptions of changes available to ordinary software projects and coding agents. Merely packaging existing tools behind prompts is insufficient.

| Work | Relevance to Semdiff |
| --- | --- |
| [Software Change Contracts](https://www.jooyongyi.com/papers/ISSTA13.pdf) | Express the intended difference between two versions while preserving other behavior. |
| [Microsoft Research SymDiff](https://www.microsoft.com/en-us/research/project/symdiff-differential-program-verifier/) | Specify and verify relationships between programs, including properties beyond equality. |
| [CrossHair diffbehavior](https://crosshair.readthedocs.io/en/latest/diff_behavior.html) | Find concrete inputs on which Python functions differ. A useful baseline for the symbolic backend. |
| [Testora](https://conf.researchr.org/details/icse-2026/icse-2026-research-track/10/Testora-Using-Natural-Language-Intent-to-Detect-Behavioral-Regressions) | Combine generated tests, differential execution and natural-language intent to investigate regressions. |

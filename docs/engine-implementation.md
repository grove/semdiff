# Verification engine implementation

[Semdiff](../README.md) / Implementation design

## Decision

Build the first engine in Python using **Python's AST and Z3's Python API**. Semdiff owns a small, typed, deterministic translation of a deliberately restricted Python subset. Z3 owns the mathematical solving. An agent can select the decision to compare, draft a change contract or explain the resulting report, but the engine does not need an LLM to execute the comparison.

The formal problem is relational verification: establish the relationship between two implementations on the same inputs. The output must characterize changed and unchanged regions and, when a contract is supplied, distinguish intended, missing, unexpected and incorrect changes. A tool that only finds some counterexamples is valuable but falls short of Semdiff's purpose.

## Technology choices

| Technology | Decision | Responsibility |
| --- | --- | --- |
| [Python AST](https://docs.python.org/3.12/library/ast.html) | Adopt for v0 | Parse source without importing the target module. Validate syntax and types, then lower supported nodes. |
| [Z3 / Z3Py](https://github.com/Z3Prover/z3) ([guide](https://microsoft.github.io/z3guide/programming/Z3%20Python/Introduction/)) | Adopt as primary solver | Satisfiability, witnesses, contradiction checks, equivalence of predicates, region coverage, and verified simplification. Use the existing `z3-solver` bindings. |
| CPython, Git, pytest and [Hypothesis](https://hypothesis.readthedocs.io/) | Adopt | Read pinned revisions, replay concrete witnesses, and test the frontend and comparison algorithms. |
| [CrossHair](https://crosshair.readthedocs.io/en/stable/diff_behavior.html) | Evaluate as baseline and optional witness provider | Existing Python symbolic execution and differential testing. Replay its findings, but absence of a difference is not proof of equivalence. |
| [SymDiff](https://github.com/boogie-org/symdiff) and [Boogie](https://github.com/boogie-org/boogie) | Study now; assess reuse after the first frontend works | Relational verification, mutual summaries, verification-condition generation and eventual interprocedural scaling. Do not make the .NET-based toolchain a v0 runtime dependency. |
| [cvc5](https://github.com/cvc5/cvc5) | Evaluate as second solver | Cross-check selected SMT-LIB obligations; investigate [Alethe certificates and Carcara checking](https://cvc5.github.io/docs-ci/docs-main/proofs/output_alethe.html) for supported theories. |
| [TLA+](https://lamport.azurewebsites.net/tla/tla.html) / [TLC](https://github.com/tlaplus/tlaplus) | Later research | Compare state-machine behaviors and bounded execution histories; not needed for scalar function equivalence. |

Start with a pinned CPython 3.12 runtime and a compatible pinned Z3 release, chosen and recorded at implementation time. Keep the number of dependencies small. Use a safe YAML parser with duplicate-key rejection and explicit schema validation for contracts. Pin development and runtime packages in a reproducible lockfile. Review licenses before distributing or incorporating code from another project.

Z3 supports much more than the initial language fragment. Supporting a solver theory is not the same thing as faithfully supporting a source-language feature. Do not expose floating point, arbitrary strings, machine overflows or heap operations merely because the solver can encode corresponding theories.

### Why direct Z3 rather than immediately adopting Boogie?

The initial functions have neither loops nor mutable state. Translating their returns and branch predicates directly into solver expressions is relatively tractable. That enables a short path from source to verified behavioral region, including source provenance.

SymDiff and Boogie offer important techniques for larger programs, particularly comparison of related procedures. Prototype their applicability to the same fixture corpus before implementing interprocedural verification ourselves. The evaluation should compare translation effort, supported semantics, proof coverage and whether they expose sufficiently precise region information. Reuse their components if they outperform the direct approach; avoid adopting a complex verification infrastructure before that evidence exists.

## What Semdiff must build

| Area | Semdiff-owned work | Established foundation |
| --- | --- | --- |
| Source semantics | Strict frontend and typed intermediate representation, with source locations and an explicit supported grammar | Python AST, symbolic execution, compiler IR |
| Revision comparison | Stable target and input alignment, comparison artifacts and replay against the exact revisions | Git, differential execution |
| Intent | Compile and validate reviewed change contracts; preserve baseline behavior outside requested changes | Relational specifications and [software change contracts](change-contracts.md) |
| Characterization | Compute symbolic regions and their output relationships; simplify and group those regions | SMT, symbolic execution, predicate simplification |
| Explanation | Produce understandable conditions and verify that they include exactly the intended inputs and outcomes | Solver-checked logical equivalence |
| Evidence | Bind claims to revisions, domain, translation, solver obligations and replay; support independent reruns | SMT-LIB, deterministic test infrastructure |
| Agent and review workflow | CLI, versioned structured reports, contract approval and eventually integrations | Existing coding agents and Git hosting |

The theoretical methods have substantial prior art. The new engineering and research work is making region characterization reliable, faithful to real code, sufficiently concise for human review, and reusable across revisions with little manual setup.

## Suggested package organization

```text
pyproject.toml
src/semdiff/
  cli.py               # compare, verify, replay, check-evidence
  revisions.py         # resolve commits and read source bytes by object ID
  scope.py             # typed inputs, domain, observation boundary
  frontend/python.py   # parse, validate, type-check and lower
  ir.py                # small typed expression DAG and source references
  contract.py          # strict parser, concrete and symbolic interpretation
  backends/z3.py       # solver adapter and serialized obligations
  compare.py           # construct classification predicates
  regions.py           # characterize, simplify, check exactness
  replay.py            # concrete runner for trusted fixtures, later isolation
  evidence.py          # versioned records and independent checking
  render.py            # deterministic human-readable report
tests/
  fixtures/            # independently derived before/after pairs and contracts
  unit/                # grammar, types, IR, predicates and verdicts
  oracle/              # exhaustive and property-based translation checks
  integration/        # symbolic analysis, witnesses and report round trips
  benchmarks/         # held-out large domains and branch-heavy cases
```

This is a proposed starting layout. Keep modules together until their responsibilities warrant separate files. Avoid building plugin systems, a hosted service, an agent framework or a generic extensible language before the symbolic core works.

## Public engine interface

The CLI and agent-facing API should share one core. Proposed operations:

```text
compare(base, candidate, scope) -> ComparisonReport
verify(base, candidate, scope, contract) -> VerificationReport
check_description(report, proposed_regions) -> CheckedDescription
check_evidence(bundle) -> EvidenceCheckResult
replay(bundle, witness_id) -> ReplayResult
```

Every result includes an explicit validity or coverage status. Likewise, a solver adapter exposes SAT with a model, UNSAT with an obligation record, or UNKNOWN with a reason. Never convert UNKNOWN to UNSAT. Establish solver capability and semantic coverage before making equivalence claims.

## Verification like Specular

[Specular](https://github.com/specular-org/Specular) uses coding agents to produce TLA+ models of systems and checks invariants against the modeled behavior. Semdiff uses the same broad principle of automated formal reasoning, with a different property to check. For sequential decisions, compare B(x) and H(x), or H(x) and E(x) under an approved change contract. This is a relational property over two executions, not a property of either execution in isolation.

The initial direct translation lets us check actual source semantics for a small subset. An agent-generated model is useful in exploratory work, but a theorem about it does not establish a theorem about source code without a justified correspondence. See [symbolic analysis](symbolic-analysis.md) for the actual comparison algorithm.

For stateful systems, investigate a product model of the old and new state machines, driven by the same logical operations and compatible initial states. Declare which responses, effects and state fields are observable, and how internal transitions and different state representations align. Check relational properties of the paired traces, including approved differences and preservation. Handle nondeterministic choices and fairness explicitly rather than assuming identical schedules imply equivalent behavior.

TLC can explore a bounded modeled state space. Proving more general correspondence or refinement would require additional techniques and justified model fidelity. Keep model-checking results separate from source-level proofs, just as Specular-style abstractions require care. This is a later research track; a v0 dependency on TLA+ would solve the wrong first problem.

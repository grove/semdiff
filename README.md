# Semdiff

**`git diff` for behavior.**

Semdiff's goal is to make changes in software behavior precise, independently verifiable and understandable to humans. It aims to bridge human intent, specifications and AI-generated implementations so that people can meaningfully review and approve the consequences of a change.

> **Status** — Early design. You can [run the worked example](docs/renewal.md) with standard Python. There is no CLI to install yet.

## Why Semdiff?

AI coding agents make it easier to produce large amounts of code. Understanding and verifying the consequences of that code becomes an increasingly important part of software development. A specification describes the intended behavior, while a source diff shows the implementation changes. Semdiff aims to connect the two by examining actual behavior across software revisions.

For every change, Semdiff aims to answer five questions.

- **What changed?** Which observable behaviors differ between the two versions?
- **Under which conditions?** Which inputs, scenarios and outcomes are affected?
- **Was it intended?** Does the actual change match the specification, and are any required changes missing?
- **What remains unchanged?** Which existing behaviors can be established to have been preserved?
- **How do we know?** What reproducible evidence supports each conclusion, and what remains unverified?

The long-term vision is to make reviewing behavioral changes as natural a part of software development as reviewing code diffs is today. Developers and domain experts should be able to understand and approve what the software will do differently without having to inspect every line of generated code.

The analysis should be systematic and its claims independently checkable. Agents can help formulate specifications and explain findings, while deterministic analysis and execution provide the evidence. Semdiff must state the scope of every guarantee and distinguish proven or exhaustively checked conclusions from sampled observations and unresolved questions.

## Why use Semdiff instead of a coding agent alone?

**Semdiff is a computational engine that coding agents can use.** A coding agent can already read a diff, suggest affected scenarios, write tests and explain its reasoning. Calling another agent to do those things would add little value.

Semdiff's technical goal is to calculate the conditions under which two implementations differ, including input spaces too large to test exhaustively. It should use symbolic execution, constraint solving and relational verification to establish what changes and what stays the same. Concrete execution should validate counterexamples against the actual revisions.

| Coding agent | Semdiff engine |
| --- | --- |
| Proposes a description of the change | Checks whether the description is exact within a declared scope |
| Selects examples to test | Searches a symbolic representation of the input space |
| Suggests that a refactor preserves behavior | Attempts to establish equivalence across the entire supported domain |
| Interprets a specification | Checks actual and intended differences with independently reviewable evidence |

For example, a change to a shipping fee can depend on both the merchandise subtotal and the shipping cost. With two integer-valued inputs in the range 0–1,000,000 cents, there are 1,000,002,000,001 possible pairs. A solver should be able to describe an affected region in terms of a few inequalities, without running the program for each pair. The [symbolic analysis design](docs/symbolic-analysis.md) makes this a concrete acceptance test.

The proposed first engine uses Python's AST, a small typed symbolic representation and Z3. CrossHair and Microsoft SymDiff provide useful comparison points; more advanced verification backends, including TLA+ model checking for stateful systems, are later investigations. See the [engine implementation design](docs/engine-implementation.md).

An agent could write a solver-backed tool itself. Semdiff earns its place by providing that reusable machinery, faithful program semantics, checked summaries and reproducible evidence across revisions. The engine must be callable and its evidence checkable without an LLM.

The small enumeration example below is a starting point for validating the semantics and review workflow. It is deliberately simple enough for an agent to replicate. **The distinctive capability is deriving and verifying meaningful behavioral differences without enumerating every input.** If Semdiff cannot demonstrate that capability, a coding-agent skill would be sufficient.

## The discount that never arrived

A team asks a coding agent to change one rule.

> Raise the renewal discount from 5% to 10% for annual plans in Norway with at least 24 completed months. Keep every other discount the same.

The agent writes a passing test for an annual plan at 25 months. A reviewer wants to know whether everyone who qualifies gets the increase and whether anyone else gets it. Here’s the review Semdiff should produce.

| Renewal in Norway | Before | Required | Proposed | Finding |
| --- | ---: | ---: | ---: | --- |
| Annual, 24 months | 5% | 10% | 5% | Missing change |
| Monthly, 25 months | 0% | 0% | 10% | Unexpected change |
| Annual, 25 months | 5% | 10% | 10% | As requested |

**The first row is easy to miss.** Both versions return 5%. A comparison that lists only changed outputs would leave out the customer who qualified for a bigger discount and never received it.

How far does each mistake extend? In the [example](docs/renewal.md), the missing increase affects annual plans in Norway at exactly 24 months. The extra discount affects monthly plans in Norway from 25 through 36 months.

We can say that precisely because the example checks all 148 combinations of two markets, two plans and 0–36 completed months. It says nothing about month 37, invoice delivery or the number of real customers affected.

## Two ways to use Semdiff

- **Compare** two revisions to discover changes. Start here when the specification is incomplete. Each finding should include the conditions, the old and new outcomes, and a small example you can replay.
- **Verify** a revision against a change contract. Describe the outcomes that should change and specify what to preserve. Semdiff checks for missing changes, unexpected changes and incorrect results, even when the right people were affected.

A refactor has a simple contract. Every observed result in scope should stay the same.

## Reviewing a change made by an agent

When an agent writes both the code and its tests, the same misunderstanding can appear in both. Semdiff starts with an independent record of the intended change.

1. **Agree on the rule.** An agent drafts a [change contract](docs/change-contracts.md) from the spec. A product owner can settle what “after two years” means by reviewing examples at 23, 24 and 25 months.
2. **Check the implementation.** The engine analyzes both revisions over a declared input space, checks their behavior against the agreed rule and replays concrete differences. It verifies the conditions behind its summary.
3. **Review the evidence.** A developer or agent can replay a failure, fix the code and run the same contract again. A change to the contract itself calls for a separate review.

The checker should work without a language model. The report should make it clear which examples were reproduced, which conclusions hold across the entire declared input range, and which questions remain open.

## Start here

| Document | What it covers |
| --- | --- |
| [Worked example](docs/renewal.md) | Run the comparison, inspect both mistakes and check the fix. |
| [Change contracts](docs/change-contracts.md) | Turn a specification into an exact rule, including what stays the same. |
| [Architecture](docs/architecture.md) | Trace a finding from two Git revisions through analysis to a reviewable report. |
| [Symbolic analysis](docs/symbolic-analysis.md) | Derive and verify exact behavioral differences across large input spaces. |
| [Engine implementation](docs/engine-implementation.md) | Technology choices, components to build, package layout and path to stateful verification. |
| [Development plan](docs/roadmap.md) | Define the first useful release and how to evaluate it against existing tools. |

The first proposed target is deterministic Python decision functions in a narrowly supported language subset, with input domains large enough to require symbolic analysis. A useful contribution at this stage is a pair of functions, the change you intended and a case a reviewer could easily miss. Synthetic examples are welcome.

## License

[Apache License 2.0](LICENSE)

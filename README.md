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
2. **Check the implementation.** The checker runs both versions on the same inputs. It checks each outcome against the agreed rule and verifies that the summary describes the cases accurately.
3. **Review the evidence.** A developer or agent can replay a failure, fix the code and run the same contract again. A change to the contract itself calls for a separate review.

The checker should work without a language model. The report should make it clear which examples were reproduced, which conclusions hold across the entire declared input range, and which questions remain open.

## Start here

| Document | What it covers |
| --- | --- |
| [Worked example](docs/renewal.md) | Run the comparison, inspect both mistakes and check the fix. |
| [Change contracts](docs/change-contracts.md) | Turn a specification into an exact rule, including what stays the same. |
| [Architecture](docs/architecture.md) | Trace a finding from two Git revisions through execution to a reviewable report. |
| [Development plan](docs/roadmap.md) | Define the first useful release and how to evaluate it against existing tools. |

The first proposed target is small, deterministic Python functions that make business decisions. A useful contribution at this stage is a pair of functions, the change you intended and a case a reviewer could easily miss. Synthetic examples are welcome.

## License

[Apache License 2.0](LICENSE)

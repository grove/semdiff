# A renewal discount in two revisions

[Semdiff](../README.md) / Worked example

This is a runnable design example. It uses only the Python standard library and illustrates the result a future Semdiff implementation should reproduce. The functions, data and report are synthetic. A coding agent could readily write this script. It serves as an independently checkable reference for the desired semantics, while [symbolic analysis](symbolic-analysis.md) defines the capability Semdiff must add beyond ordinary testing.

## Start with the decision

A product owner asks to increase the annual renewal discount in Norway “after two years.” One developer reads that as 24 completed months. Another reads it as more than 24. Two questions settle the rule before anyone looks at the patch.

| Question | Agreed answer |
| --- | --- |
| Does an annual plan qualify on its second anniversary? | Yes, starting at month 24. |
| Does the change apply to monthly plans? | No. Keep their current discount. |

The [change contract](change-contracts.md#renewal-contract) sets the discount to 10% for annual plans in Norway at 24 completed months or more. All other discounts must match the previous version. The function returns a whole percentage, so 10 means 10%. The two markets in this example are Norway (`NO`) and Sweden (`SE`).

## Run the comparison

Save the block as `renewal.py` and run `python3 renewal.py`. The first two functions stand in for the two Git revisions. The third is an independent description of the expected result. A real checker would read that rule from the reviewed contract.

```python
from collections import Counter
from itertools import product


def before(market: str, plan: str, months: int) -> int:
    return 5 if plan == "annual" else 0


def proposed(market: str, plan: str, months: int) -> int:
    if market == "NO" and months > 24:
        return 10
    return 5 if plan == "annual" else 0


def required(market: str, plan: str, months: int) -> int:
    if market == "NO" and plan == "annual" and months >= 24:
        return 10
    return before(market, plan, months)


def classify(old, expected, actual):
    if actual == expected:
        return "preserved" if old == expected else "applied"
    if old == expected:
        return "unexpected"
    if old == actual:
        return "missing"
    return "incorrect"


def review(candidate):
    counts = Counter()
    examples = {}
    inputs = product(("NO", "SE"), ("annual", "monthly"), range(37))
    for case in inputs:
        results = before(*case), required(*case), candidate(*case)
        finding = classify(*results)
        counts[finding] += 1
        examples.setdefault(finding, (case, results))
    for finding in sorted(counts):
        case, results = examples[finding]
        print(finding, counts[finding], case, results)


review(proposed)
```

The last tuple in each line is the discount **before**, **required** and **proposed**, in that order.

```text
applied 12 ('NO', 'annual', 25) (5, 10, 10)
missing 1 ('NO', 'annual', 24) (5, 10, 5)
preserved 123 ('NO', 'annual', 0) (5, 5, 5)
unexpected 12 ('NO', 'monthly', 25) (0, 0, 10)
```

## Read the result

A plain comparison finds **24 changed outputs**. The contract requires **13 changed outputs**. Simply subtracting those numbers would hide the missing case.

| Finding | Exact conditions in this example | Cases |
| --- | --- | ---: |
| Applied | Norway, annual, months 25–36 | 12 |
| Missing | Norway, annual, month 24 | 1 |
| Unexpected | Norway, monthly, months 25–36 | 12 |
| Preserved | All remaining inputs in the declared domain | 123 |

Start with the passing annual plan in Norway at 25 months. Moving back a single month reveals the boundary error. Changing only the plan to monthly reveals that the candidate ignores the billing interval.

The counts describe the **148 possible inputs we chose**. They carry no information about how frequently each case occurs. The only observed output is the percentage. The example cannot establish that an invoice actually received the discount.

## Check the fix

Replace the condition in `proposed` with the following line, leaving the rest of the function alone.

```python
    if market == "NO" and plan == "annual" and months >= 24:
```

Run the same script again with the same contract and inputs.

```text
applied 13 ('NO', 'annual', 24) (5, 10, 10)
preserved 135 ('NO', 'annual', 0) (5, 5, 5)
```

For one more check, change only the fixed function’s `return 10` to `return 8`. Exactly the right 13 cases change, yet every one receives the wrong discount. A checker that compared eligibility alone would miss all 13 errors.

## What remains to build

The script puts both versions side by side, restates the requirement by hand and prints one example per category. The [proposed engine](architecture.md) must load separate revisions, evaluate a reviewed rule, derive and verify symbolic conditions without enumerating the domain, and keep enough evidence to replay a finding. The [large-domain shipping example](symbolic-analysis.md#acceptance-example) tests that distinction.

# SWYNEX repository workflow

This project demonstrates a branch workflow and protected release path using fictional practice data.

## Inputs and outputs

- `practice-data.csv` — original supplied practice input; preserved unchanged.
- `working-data.csv` — separate working copy.
- `data-dictionary.csv` and `mock-input.json` — supplied reference files.
- `test-missing-input.csv` and `test-negative-duration.csv` — synthetic validation cases.
- `validation-results.csv` — expected and observed results for the checks.
- `workflow.md` — workflow diagram.
- `assumptions.md` — documented input assumptions.

## Workflow

Create a feature branch, make and review changes through a pull request, then merge to `main`. The active `Protect main release` ruleset targets the default branch and requires changes to go through a pull request.

## Validation

The checks are manual comparisons of the supplied and synthetic CSV files against the documented assumptions. See `validation-results.csv` for expected results, observed results, and evidence references. No automated validator is included.

## Assumptions and limitations

The supplied records are fictional practice data, not real client data. For the negative-duration test only, this exercise assumes `duration_seconds` must be zero or greater; the data dictionary does not specify that constraint. These checks demonstrate the repository workflow and do not establish production behavior.

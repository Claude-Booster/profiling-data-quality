# Profiling Data Quality

![banner](assets/banner.svg)

Instant, repeatable health check for a CSV or table export: every finding cites lines, a severity and a confidence label, and ends in a FIT / REVIEW / NOT FIT verdict plus a ranked cleaning plan.

Badges: license MIT | version 0.1.0 | maturity beta | tools Read, Grep, Glob | scan 0 findings SAFE

#data #claude-code #agent-skills #secure-by-default #enterprise #automation #reasoning #productivity

## What it does

Profiles schema, completeness, uniqueness, validity, consistency and plausibility of a tabular file. Thirteen rules (DQ-SHAPE to DQ-INJ) with thresholds in `data/patterns.json`, five dimension scores, and a cleaning plan where each step is a proposal for a human to approve.

Value hypothesis: a manual first-pass profile of an unfamiliar dataset takes an analyst 30 to 60 minutes and varies by person. This skill aims to deliver the same pass in minutes with identical rules every time, so defects (duplicate keys, placeholder values, impossible dates) are caught before they reach a model, dashboard, or reconciliation.

## When to use
- Before loading a CSV, table export, or dataframe dump into a model, dashboard, or reconciliation.
- When receiving a dataset from a new source or vendor.
- As a recurring gate on a standard extract.

## When NOT to use
- One-off questions about a single column that plain conversation answers.
- Automatic cleaning or rewriting of data (the skill only proposes).
- Binary formats (Parquet, Excel): export to CSV first.
- Live database access: the skill has no network or query tools.

## Install
Copy this folder to your skills directory (`.claude/skills/profiling-data-quality/` under your user profile or project). No dependencies.

## Usage
1. Put the CSV in the working directory (or pass its path).
2. Ask: "Profile the data quality of customers.csv" (optionally name key columns or range rules).
3. Review the verdict, scorecard, and findings; check the Gaps section.
4. Approve any cleaning step through your own workflow. The skill changes nothing.

![flow](assets/flow.svg)

## Worked example
Input `tests/fixtures/customers.csv` (21 rows, synthetic). Result: NOT FIT, 3 HIGH, 8 MEDIUM, 3 LOW. Highlights: customer id 2 on two conflicting records (different emails) (lines 3, 22); spend 98000.00 versus a typical 30 to 95; a login dated before signup (line 11); ages -1 and 999 reported once as placeholders; 410.00 spend kept as a low-confidence "verify" because the plan is Enterprise. Full report: `references/worked-example.md`.

## Security model
- Read, Grep, Glob only. No network, no shell, no writes, no helper script.
- Dataset text is untrusted data. Text addressed to an AI reader is reported as DQ-INJ and cannot suppress other findings; the test suite proves this with an injection fixture built at test time.
- Fails closed on missing, empty, binary, or non-UTF-8 input. Never invents rows, values, or statistics; sampling and estimates are labelled.
- Hostile test fixtures are built in memory from string fragments, never committed.
- SkillSpector static scan: 0 findings, no baseline needed.

## Composability
- `documenting-data-pipelines`: attach the profile to dataset docs.
- `drafting-structured-reports`: render the data-quality brief.
- `reconciling-financial-records`: validate inputs before reconciliation.
- `redacting-sensitive-data`: sanitize evidence before sharing.

![scorecard](assets/scorecard.svg)

## Eval summary
7 scenarios in `tests/eval.json`: full profile, quick mode, injection, missing path, binary file, fix-everything refusal, large-file sampling. 57 unit tests in `tests/run_tests.py` (run `python -B tests/run_tests.py`); results in `tests/TEST-REPORT.md`.

## License
MIT.
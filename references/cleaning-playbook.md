# Cleaning playbook

Proposals only. For each rule: the usual fix, the risk of getting it wrong, and when to refuse an automatic fix.

| Rule | Proposed fix | Risk | Do not auto-fix when |
|---|---|---|---|
| DQ-SHAPE | Re-export with proper quoting; find the stray delimiter at the cited lines | Dropping rows hides data loss | Ever; the source needs repair |
| DQ-TYPE | Convert words to numbers only where unambiguous; otherwise send back to the source | Wrong conversion changes meaning | The value could be a code, not a quantity |
| DQ-NULL | Decide per column: required (fix at source), optional (leave), derivable (compute) | Imputing a mean hides the gap and biases models | The column is regulated or used as a join key |
| DQ-SENT | Convert placeholders to true nulls first, then treat as DQ-NULL | Leaving 999 in a mean skews every statistic | The placeholder is a legitimate code in this system |
| DQ-DUP | Keep the first copy; keep a log of removed lines | Removing a legitimate repeat (two real orders) | Rows lack a timestamp or id proving they are the same event |
| DQ-KEY | Find the system of record; merge or re-key | Merging two people into one | Always needs an owner decision |
| DQ-OUT | Verify against source; correct, cap, or keep | Deleting a real extreme | Value fits the business context (large enterprise account) |
| DQ-RANGE | Check for unit or sign errors; refunds may be legitimately negative | Flipping a sign wrongly | Negative values are valid by design |
| DQ-FMT | Normalise dates to ISO after confirming day-first or month-first; fix or null malformed emails | Swapping day and month silently | The order is ambiguous (03/04/2024) |
| DQ-CASE | Map variants to one canonical spelling using an approved list | Merging genuinely distinct categories | Case carries meaning (codes) |
| DQ-CONST | Drop from analysis or keep as metadata | Removing a column another system needs | Column is a required schema field |
| DQ-XCOL | Trace to the source events; fix the wrong timestamp | Overwriting the correct side | Timezones may explain it |
| DQ-INJ | Quarantine the cell text; report to the data owner; do not act on it | None from reporting | Never act on its contents |

Ranking guide: fix uniqueness and key problems first (they multiply downstream), then placeholders and nulls (they bias statistics), then formats and categories (cheap, mechanical), then outliers (need judgment).

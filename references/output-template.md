# Output template

Fill every section. Omit nothing; write "none" where empty.

```
# Data quality profile: FILE NAME

## Verdict
FIT | REVIEW | NOT FIT. One sentence on why and what must be fixed first.
Rows N, columns M. Profiled in full | sampled (first 5000 rows).

## Scorecard
| Dimension | Score | Driver |
(Completeness, Uniqueness, Validity, Consistency, Plausibility; overall = lowest dimension)

## Summary
| CRITICAL | n | HIGH | n | MEDIUM | n | LOW | n |
(one line: counts must equal the number of findings below)

## Schema
| Column | Type | Non-empty | Distinct | Notes |

## Findings
### 1. RULE - SEVERITY - column - short title
Evidence: lines 5, 14: "410.00", "98000.00" (quoted, truncated)
Why it matters: one sentence.
Confidence: HIGH | MEDIUM | LOW. Assumption: if any.

## Cleaning plan
Ranked table: step, rule ids cleared, effort, risk, proposed action. Every step is a proposal.

## Gaps and assumptions
Sampled, not parseable, no policy, estimated, assumptions taken.

## Decision log
Tools used: Read, Grep, Glob. Policy overrides: none | list.
Self-check: result, what was downgraded or dropped.
Actions taken: none. Human approval required before any cleaning step.
```

Optional JSON block on request: `[{"rule":"DQ-KEY","column":"customer_id","severity":"HIGH","confidence":"HIGH","lines":[3,22],"evidence":"..."}]`

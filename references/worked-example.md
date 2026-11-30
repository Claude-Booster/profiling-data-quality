# Worked example

Input: `tests/fixtures/customers.csv` (synthetic, 21 data rows, 10 columns; line 1 is the header). Query: "Assess the quality of customers.csv before we load it into the churn model." Output below is what the skill should produce; the test suite checks it against the golden findings.

# Data quality profile: customers.csv

## Verdict
NOT FIT. Three HIGH problems must be fixed or explicitly accepted first: a customer id carried by two conflicting records, an implausible spend of 98000.00, and a login dated before signup.
Rows 21, columns 10. Profiled in full.

## Scorecard
| Dimension | Score | Driver |
|---|---|---|
| Completeness | 74 | 2 empty emails, placeholder ages (-1, 999), N/A country |
| Uniqueness | 65 | conflicting customer_id 2, one duplicate row |
| Validity | 57 | text in age, negative spend, mixed dates, bad email, constant currency |
| Consistency | 65 | login before signup, plan spelled three ways |
| Plausibility | 75 | spend outliers 410.00 and 98000.00 |

Overall: 57 (lowest dimension, Validity).

## Summary
| CRITICAL | 0 | HIGH | 3 | MEDIUM | 8 | LOW | 3 |

## Findings

### 1. DQ-KEY - HIGH - customer_id - Same id on two different records
Evidence: lines 3 and 22: id 2 is "ben.cole@example.test" and "ben.cole@work.example.test"; every other field matches.
Why it matters: joins on customer_id will fan out or pick the wrong email.
Confidence: HIGH.

### 2. DQ-OUT - HIGH - monthly_spend - Extreme spend values
Evidence: lines 5 and 14: "410.00", "98000.00". IQR fences [-64.40, 186.00]; both are beyond 3 times the IQR.
Why it matters: one value of 98000.00 dominates any mean or regression on spend.
Confidence: HIGH for 98000.00 (about 1000 times the typical 30 to 95). LOW for 410.00: it is an Enterprise plan, so it is plausible; verify, do not fix.

### 3. DQ-XCOL - HIGH - last_login vs signup_date - Login before signup
Evidence: line 11: signup_date "2024-04-18", last_login "2024-04-01".
Why it matters: impossible event order breaks tenure and recency features.
Confidence: HIGH. Line 7 (signup "03/15/2024") could not be compared: not parseable.

### 4. DQ-SENT - MEDIUM - age - Placeholder ages
Evidence: lines 8 and 11: "-1" and "999". Effective missing rate with the empty cell on line 16: 3 of 21 (14.3 percent).
Why it matters: the mean age would be pulled far above any real age if 999 is kept as a number.
Confidence: HIGH. Reported once here, not again as RANGE or OUT.

### 5. DQ-TYPE - MEDIUM - age - Text in a numeric column
Evidence: line 18: "thirty-five".
Why it matters: type inference fails or the row is dropped on load.
Confidence: HIGH that it is not numeric; MEDIUM that the intended value is 35.

### 6. DQ-NULL - MEDIUM - email - Empty emails
Evidence: lines 6 and 16: 2 of 21 (9.5 percent).
Confidence: HIGH.

### 7. DQ-RANGE - MEDIUM - monthly_spend - Negative spend
Evidence: line 13: "-28.50".
Why it matters: a negative may be a refund or a sign error.
Confidence: MEDIUM. Assumption: spend should be non-negative (default range hint).

### 8. DQ-FMT - MEDIUM - signup_date - Mixed date formats
Evidence: line 7 is "03/15/2024"; the other 20 rows are ISO (2024-01-05 style).
Confidence: HIGH that formats differ; the value reads as month-first because 15 cannot be a month.

### 9. DQ-FMT - MEDIUM - email - Malformed address
Evidence: line 9: "hugo.weber.example.test" (no at sign).
Confidence: HIGH.

### 10. DQ-CASE - MEDIUM - plan - Category spelled three ways
Evidence: line 8 "pro " (trailing space) and line 10 "PRO" versus "Pro".
Why it matters: group-bys split one plan into three.
Confidence: HIGH.

### 11. DQ-DUP - MEDIUM - (row) - Duplicate row
Evidence: line 21 repeats line 2 exactly. 1 of 21 rows (4.8 percent, just under the 5 percent HIGH band).
Confidence: HIGH.

### 12. DQ-SENT - LOW - country - Placeholder country
Evidence: line 7: "N/A". Effective missing 1 of 21 (4.8 percent).
Confidence: HIGH.

### 13. DQ-NULL - LOW - age - Empty age
Evidence: line 16: 1 of 21 (4.8 percent).
Confidence: HIGH.

### 14. DQ-CONST - LOW - currency - Single value on every row
Evidence: always "USD" across all 21 rows.
Confidence: LOW that it is a problem; it may be a deliberate schema column.

## Cleaning plan
| Step | Clears | Effort | Risk | Proposed action |
|---|---|---|---|---|
| 1 | DQ-KEY, DQ-DUP | M | Merging two people | Ask the data owner which id-2 email is correct; drop the repeat of line 2 after confirming it is not a second signup |
| 2 | DQ-OUT, DQ-RANGE | S | Deleting a real extreme | Check 98000.00 and -28.50 against billing; keep 410.00 if the account is Enterprise |
| 3 | DQ-XCOL, DQ-FMT (date) | S | Day and month swap | Trace line 11 to source events; normalise dates to ISO after confirming month-first |
| 4 | DQ-SENT, DQ-NULL, DQ-TYPE | S | Hiding missingness | Convert -1, 999, N/A to true nulls; decide age policy; fix "thirty-five" |
| 5 | DQ-CASE, DQ-FMT (email) | S | Merging distinct plans | Map plan to Basic, Pro, Enterprise; null or fix the bad email |
| 6 | DQ-CONST | S | Dropping a needed column | Keep as metadata or drop from features |

## Gaps and assumptions
Sampled: no (21 rows). Not parseable: line 7 signup_date for the cross-column check. No policy: default range hints used (age 0 to 120, spend not negative). Assumed month-first for "03/15/2024".

## Decision log
Tools used: Read, Grep, Glob. Policy overrides: none.
Self-check: re-opened lines 3, 5, 11, 14, 22 for the HIGH findings and confirmed quoted values; confirmed 999 and -1 were excluded from the range and outlier checks; summary counts equal the 14 findings; scores follow the penalty table. Downgraded none, dropped none.
Actions taken: none. Human approval required before any cleaning step.

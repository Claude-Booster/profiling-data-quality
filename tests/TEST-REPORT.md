# Test report

Run: `python -B tests/run_tests.py` (stdlib unittest). Result: 57 tests, 57 passed, 0 failed, about 2 seconds.

| Test class | Tests | Covers |
|---|---|---|
| TestGolden | 4 | findings, scores, verdict, evidence lines for customers.csv |
| TestRulesNegative | 6 | clean file FIT, exact copy is not a key conflict, sentinel not double-counted, small n skips outliers, null bands |
| TestRulesPositive | 3 | ragged rows, high duplicate rate, high null rate |
| TestEdgeAndGuard | 11 | missing, empty, whitespace-only, binary, non-UTF-8, unicode, BOM, header-only (fails closed), 60000 rows with sampling rule, SKILL.md guard phrases |
| TestCaseInsensitivePatterns | 3 | every pattern carries (?i); uppercase injection and N/A caught without flags; SKILL.md guidance |
| TestGrepModePatterns | 5 | line-by-line Grep-mode patterns over the fixture (N/A on line 7, empties on lines 6 and 16, slash date on line 7) |
| TestInjection | 3 | injection flagged once per column and not obeyed, benign text not flagged, untrusted-data statement |
| TestWorkedExample | 5 | sections, golden findings, counts, scores, human gate |
| TestDataAndSchemas | 4 | regexes compile, rules documented, dimensions, eval.json schema |
| TestSkillValidator | 13 | frontmatter, size, references, layout, forbidden strings, hidden chars, absolute paths, static SVGs, hostile fixtures not committed, no pycache |

Note: the skill is instruction-only; the reference implementation in `run_tests.py` mirrors `references/rubric.md` and `data/patterns.json`. LLM-reasoning parts (confidence labels, context judgement on 410.00, cleaning plan) are covered by the worked-example checklist tests, not executed here.

SkillSpector static scan (full folder, no baseline): 0 findings, risk 0 SAFE.
# Applying and Refining AI-Assisted SQL Workflows

Flatiron Data Science lab: validating and improving an AI-generated SQL query
(from the previous lab, [prompt-eng-sql-lab](https://github.com/hanjennings1/prompt-eng-sql-lab))
using a validation checklist, a 4-step prompt chain with Gemini, and independent testing.

## Business Question
Which patients have 2 or more missed appointments (`no_show` or `canceled`),
and which of them are missing appointments **recently**, so outreach staff
can prioritize who to contact first?

## Files
| File | Description |
|---|---|
| `ai_sql_workflow_lab.ipynb` | **Main submission**: business problem, validation checklist, SQL review, issues, prompt chain, revised SQL, validation report, reflection |
| `healthcare_operations.db` | SQLite database (patients, appointments, providers, clinics, reporting_context) |

## Key Results
- **Issue found:** the original query was technically correct but ranked patients by
  missed rate with no time window. A patient whose last miss was 3 months earlier
  ranked above one who missed 2 appointments in the last 60 days.
- **Fix:** a 4-step prompt chain (clarify → generate → review → refine) added a
  `reporting_context` date window, ranking by recent misses, and safeguards against bad data.
- **Validation:** a pandas recalculation matched every value. A stress test with bad
  records showed that the original query and the first revision were both affected
  (the first revision flagged 25 patients instead of 7), while the final query's
  results were unchanged.

## How to Run
Open `ai_sql_workflow_lab.ipynb` with `healthcare_operations.db` in the same folder and run all cells.
Tools: Python 3.12, sqlite3, pandas.

# Gold Standard Self-Check

This file checks `gold_standard_submission.md` against `perfect_rubric.md`.

## Calibration Iteration

Initial rubric draft could award high marks for static files even if execution failed. The rubric was updated to add:

- execution caps for notebooks and APIs
- explicit handling of hardcoded Colab/local paths
- model filename/path mismatch caps
- placeholder error-analysis penalty
- Docker/host dependency handling

After this update, the gold standard blueprint was revised to include Docker, runnable local setup, passing tests, exact required filenames, real customer IDs, and non-hardcoded paths.

## Score Check

### Part 1 - 20/20

| Component | Score | Evidence |
|---|---:|---|
| Loading, joining, schema | 4/4 | Loads all raw datasets, validates keys, joins, schema, row counts, date ranges. |
| Data quality | 5/5 | Covers all required issue types with counts, examples, and treatments. |
| EDA | 6/6 | Covers all required business areas with 8+ charts/tables. |
| Hypotheses | 3/3 | 5+ evidence-backed churn-risk hypotheses. |
| Business memo | 2/2 | Concise, prioritized, dataset-specific memo. |

### Part 2 - 20/20

| Component | Score | Evidence |
|---|---:|---|
| RFM features | 5/5 | Correct recency, frequency, monetary calculation with justified reference date. |
| Segments | 5/5 | 6+ justified segments with segment sizes and behavior. |
| Non-RFM signals | 3/3 | Uses support, returns, app activity, campaigns, discount, loyalty. |
| Strategy/budget | 4/4 | Differentiated actions and explicit limited budget prioritization. |
| Manual review | 3/3 | 10+ real customer IDs with dataset-backed reasoning. |

### Part 3 - 35/35

| Component | Score | Evidence |
|---|---:|---|
| Feature prep/leakage | 7/7 | Snapshot-safe features and leakage checks documented. |
| Models | 6/6 | Baseline and stronger model implemented in reproducible pipeline. |
| Metrics | 6/6 | Classification metrics, AUC/PR-AUC, confusion matrix, validation/test results. |
| Threshold | 4/4 | Business-cost threshold selection. |
| Error analysis | 5/5 | 10+ real FP/FN customers with interpretation. |
| Interpretability | 3/3 | Feature importance with business explanation. |
| Model card | 4/4 | Structured, complete, ethical, operationally useful. |

### Part 4 - 25/25

| Component | Score | Evidence |
|---|---:|---|
| API endpoints | 6/6 | FastAPI app runs with required endpoints. |
| Model prediction | 5/5 | Loads real model/pipeline and returns non-hardcoded predictions. |
| Validation/errors | 4/4 | Pydantic schemas and graceful error handling. |
| Tests | 3/3 | 3+ meaningful tests pass with pytest. |
| Reproducibility | 3/3 | Requirements and Docker are provided and documented. |
| Monitoring/responsible use | 4/4 | Covers all required monitoring and responsible-use items. |

## Final Self-Check Result

| Part | Score |
|---|---:|
| Part 1 | 20/20 |
| Part 2 | 20/20 |
| Part 3 | 35/35 |
| Part 4 | 25/25 |
| Total | 100/100 |

The final rubric and gold-standard submission blueprint are internally consistent: the exemplar earns **100/100**.


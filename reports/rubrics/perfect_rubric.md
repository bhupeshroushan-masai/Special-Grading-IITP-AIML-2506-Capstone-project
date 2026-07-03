# Perfect Rubric - D2C Customer Churn Intelligence & Retention API

This rubric grades the capstone exactly against the question requirements, with both static artifact review and execution-based verification.

## Global Submission Rules

Apply these before part-wise grading.

| Rule | Grading Action |
|---|---|
| Repository is private, inaccessible, empty, unrelated, or not a GitHub repository | Score that part `0`, unless evaluator has separate authorized access. |
| Answer box contains non-GitHub link, multiple unrelated links, Drive/zip/screenshot only, or explanatory text instead of the required repository link | Deduct up to 25% of that part, or score `0` if the repository cannot be identified. |
| Same repository submitted for all parts without clear independent part-specific structure | Deduct 20-50% depending on whether each part is independently runnable. |
| Required files missing or renamed without README explanation | Deduct under the relevant component and reproducibility. |
| Code cannot be run because of hardcoded local-only paths, missing credentials, Colab-only paths, or missing data-loading instructions | Deduct substantially from execution/reproducibility components. |
| Generic AI-like text not tied to dataset outputs | Award low marks for reasoning/report components even if files exist. |
| Data leakage in modeling/API features | Major deduction in Part 3/4; severe leakage may cap Part 3 at 18/35 and Part 4 at 15/25. |

## Execution Verification Standard

Evaluator should run:

- `pip install -r requirements.txt`
- all notebooks/scripts in the order described in README
- API tests with `pytest`
- FastAPI import and basic endpoint calls

Reasonable dataset setup is allowed if README clearly explains it. Hardcoded `/content/drive`, absolute user paths, or missing file names are submission issues.

If Docker is provided and host execution fails because of system libraries, Docker may be used as the execution environment. If Docker is absent, host execution failure counts against reproducibility.

## Part 1 - Data Audit, EDA & Business Understanding [20]

Required files: `README.md`, `eda_audit.ipynb`, `data_quality_report.md`, `business_memo.md`, `requirements.txt`.

| Component | Marks | Full-Credit Criteria |
|---|---:|---|
| Correct loading, joining, schema understanding | 4 | Loads all raw datasets; shows schemas, row counts, keys, date ranges; validates joins and customer coverage; uses relative paths or clear setup. |
| Data-quality audit and treatment recommendations | 5 | Covers missing values, duplicate/duplicate-like records, invalid/unusual values, outliers, join/key issues, date consistency, and leakage-risk columns; gives practical treatments with counts/examples. |
| Meaningful EDA and visual analysis | 6 | Covers demographics/profile, order behavior, monetary behavior, support issues, returns/refunds, web/app activity, campaign/intervention history, and churn distribution with at least 6 meaningful charts/tables. |
| Churn-risk hypotheses grounded in evidence | 3 | At least 5 hypotheses, each tied to dataset chart/table/statistic and a concise explanation. |
| Business memo clarity and prioritization | 2 | Concise business-facing memo with prioritized investigation areas, not generic churn commentary. |

Execution cap: If `eda_audit.ipynb` cannot run with documented setup, Part 1 should normally be capped at 14/20. If it uses inaccessible hardcoded local/Colab paths, cap at 11/20 unless outputs are exceptionally strong.

## Part 2 - RFM Segmentation & Retention Strategy [20]

Required files: `README.md`, `rfm_segmentation.ipynb`, `segments.csv`, `retention_strategy.md`, `manual_review_cases.md`, `requirements.txt`.

| Component | Marks | Full-Credit Criteria |
|---|---:|---|
| Correct RFM feature creation | 5 | Correct recency, frequency, monetary calculation from order data; reference date justified; handles returns/refunds and duplicates where relevant. |
| Segment design and justification | 5 | At least 5 clear segments; logic is explicit; segment sizes and behavioral profiles are shown; segment labels match evidence. |
| Use of non-RFM behavioural/support signals | 3 | Uses at least 2 non-RFM signals such as support tickets, return rate, app activity, campaigns, discount use, category diversity, or loyalty tier. |
| Retention strategy and budget prioritization | 4 | Gives differentiated retention action per segment, expected business value, limited budget, and clear prioritization rationale. |
| Manual review cases and reasoning quality | 3 | At least 10 real customer IDs with feature evidence and specific retention decision/reasoning. |

Execution cap: If notebook cannot run with documented setup, cap at 14/20. If `retention_strategy.md` or `manual_review_cases.md` is empty, cap at 10/20 even if notebook runs.

## Part 3 - Churn Prediction Model & Model Card [35]

Required files: `README.md`, `churn_model.ipynb`, `model.pkl` or clearly documented equivalent, `metrics.json`, `error_analysis.md`, `model_card.md`, `requirements.txt`.

| Component | Marks | Full-Credit Criteria |
|---|---:|---|
| Correct feature preparation and leakage prevention | 7 | Uses modeling snapshot or time-safe feature table; excludes target, future/post-snapshot data, IDs, split leakage; documents leakage controls. |
| Baseline and stronger model implementation | 6 | Trains at least one simple baseline and one stronger classifier; pipeline/preprocessing is reproducible. |
| Evaluation using suitable metrics | 6 | Uses precision, recall, F1, ROC-AUC or PR-AUC, confusion matrix, and split-specific evaluation; accuracy alone is insufficient. |
| Threshold selection and business justification | 4 | Chooses threshold using validation/business trade-off; explains false negative vs false positive cost. |
| Error analysis with specific customer examples | 5 | Includes false positives and false negatives with at least 10 real customer IDs, probabilities/features, interpretation, and business risk. |
| Feature importance/interpretability | 3 | Shows top drivers using model importance, coefficients, SHAP/permutation, or equivalent with business interpretation. |
| Model card quality and ethical framing | 4 | Structured model card covering intended use, data, approach, performance, limitations, ethical risks, monitoring, and when not to use. |

Execution cap: If model notebook/script cannot run due code errors or missing files, cap at 27/35. If failure is only a documented system dependency and Docker works, do not cap. If `error_analysis.md` has placeholder IDs, max error-analysis score is 1/5.

## Part 4 - FastAPI Churn Scoring Service & Reproducible ML Workflow [25]

Required files: `README.md`, `app/main.py`, `model.pkl` or `train_model.py`, `requirements.txt`, `tests/` or `test_api.py`, `monitoring_plan.md`.

| Component | Marks | Full-Credit Criteria |
|---|---:|---|
| Working API structure and endpoints | 6 | FastAPI app runs; implements `GET /health`, `POST /predict`, `POST /batch_predict`; README gives run command. |
| Model loading and valid prediction response | 5 | Loads saved model/pipeline or trains it; predictions are not hardcoded; response includes probability, class, risk level/explanation. |
| Input validation and error handling | 4 | Uses Pydantic schemas with field types/ranges; handles invalid payloads, empty batch, missing model, unknown categories gracefully. |
| API tests | 3 | At least 3 meaningful tests covering health, predict, batch predict, and validation/error cases; tests pass with `pytest`. |
| Reproducibility setup / Docker readiness | 3 | `requirements.txt` works; no local-only paths; Dockerfile or fully documented local setup. Full 3 requires Docker or very robust setup. |
| Monitoring and responsible-use plan | 4 | Covers data drift, prediction distribution, business outcomes, API errors, retraining triggers, and responsible use/non-use. |

Execution cap: If `app/main.py` cannot import, cap at 15/25. If model file name/path mismatch prevents loading, cap at 13/25. If no runnable Python API exists, cap at 8/25.

## Overall Conversion

Total score is the sum of all parts: `20 + 20 + 35 + 25 = 100`.

Marks out of 10: `total / 10`.


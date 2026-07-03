# Gold Standard Submission Blueprint

This is the ideal submission that should earn 100/100 under `perfect_rubric.md`.

## Repository Set

Four separate public GitHub repositories:

1. `d2c-churn-part1-eda-audit`
2. `d2c-churn-part2-rfm-retention`
3. `d2c-churn-part3-churn-model`
4. `d2c-churn-part4-fastapi-service`

Each repository is independently runnable, uses relative paths, has a clear `README.md`, and contains no secrets or local-only paths.

## Part 1 Gold Repository

Required files:

- `README.md`
- `eda_audit.ipynb`
- `data_quality_report.md`
- `business_memo.md`
- `requirements.txt`
- `outputs/` with charts/tables

Notebook includes:

- loading all raw CSVs
- schema tables for each file
- customer key coverage and join validation
- date range checks
- leakage-risk column list
- at least 8 charts/tables covering demographics, orders, spend, support, returns, web/app, campaigns, churn distribution
- 5+ churn-risk hypotheses tied to charts/tables

Reports include:

- exact missing counts and treatment plan
- duplicate-like order examples
- outlier examples
- invalid/unusual values
- date consistency and post-snapshot leakage warnings
- business memo prioritizing app inactivity, support friction, high returns, low satisfaction, and campaign fatigue

## Part 2 Gold Repository

Required files:

- `README.md`
- `rfm_segmentation.ipynb`
- `segments.csv`
- `retention_strategy.md`
- `manual_review_cases.md`
- `requirements.txt`

Notebook includes:

- RFM calculation with justified reference date
- duplicate/order-return treatment
- segment scoring logic
- at least 6 segments
- non-RFM features: support tickets, return rate, app activity, campaign clicks, discount usage, loyalty tier
- charts showing segment size, revenue, churn proxy, support load, return behavior

`segments.csv` contains:

- `customer_id`
- `segment_name`
- `recency`
- `frequency`
- `monetary`
- `support_ticket_count`
- `return_rate`
- `sessions_30d`
- `campaign_clicks_30d`
- `avg_discount_pct`
- `priority_score`

Reports include:

- action per segment
- expected business value
- fixed campaign budget, e.g. `₹100,000`
- priority order and reason
- at least 10 real customer IDs with conflicting signals and recommended action

## Part 3 Gold Repository

Required files:

- `README.md`
- `churn_model.ipynb`
- `model.pkl`
- `metrics.json`
- `error_analysis.md`
- `model_card.md`
- `requirements.txt`

Notebook includes:

- modeling snapshot loading
- target and split validation
- leakage checks
- baseline Logistic Regression
- stronger model such as Random Forest/Gradient Boosting
- preprocessing pipeline
- validation and test metrics
- threshold search on validation set
- final threshold selected from business cost trade-off
- feature importance chart
- saved model/pipeline

`metrics.json` includes:

- accuracy
- precision
- recall
- F1
- ROC-AUC or PR-AUC
- confusion matrix values
- selected threshold
- validation/test split names

`error_analysis.md` includes:

- false positive business risk
- false negative business risk
- at least 10 real customer IDs
- predicted probability, actual label, predicted label, and interpretation

`model_card.md` includes:

- intended use
- out-of-scope use
- data and snapshot date
- model approach
- metrics
- threshold
- limitations
- ethical risks
- monitoring plan
- retraining triggers

## Part 4 Gold Repository

Required files:

- `README.md`
- `app/main.py`
- `model.pkl` or `train_model.py`
- `requirements.txt`
- `tests/test_api.py`
- `monitoring_plan.md`
- `Dockerfile`

API behavior:

- `GET /health` returns status and model metadata
- `POST /predict` validates one payload and returns:
  - `churn_probability`
  - `predicted_class`
  - `risk_level`
  - `risk_explanation`
- `POST /batch_predict` validates multiple payloads and preserves row/customer order

Tests:

- health endpoint
- predict endpoint
- batch predict endpoint
- validation failure for bad payload
- empty batch behavior
- response probability range
- explanation changes with risk drivers

README includes:

- project overview
- setup
- install command
- train or model-loading command
- run command
- endpoint docs
- sample request/response
- test command
- Docker build/run command
- model/source data notes

Monitoring plan includes:

- data drift
- prediction distribution
- business outcomes
- API errors/latency
- retraining triggers
- responsible-use and non-use guidance


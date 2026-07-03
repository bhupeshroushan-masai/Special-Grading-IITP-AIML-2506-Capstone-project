# Question-Based Rubric - D2C Churn Capstone

This rubric follows the question text closely. It grades the listed mark components and required outputs. Execution/runnability issues are considered under the relevant component and reproducibility expectations, but no extra hard caps are applied unless the original question directly requires the artifact or behavior.

## Global Rules

- Each part is graded independently.
- Required files should receive credit when present and meaningful, even if filenames/locations are slightly different but discoverable.
- Execution issues reduce marks, especially when the question asks for runnable/reproducible work, but content quality, outputs, and reasoning are still credited.
- Local-only or Colab-only paths reduce reproducibility marks, but do not automatically zero a part if outputs/reports demonstrate completed work.
- Missing submitted repository link for a part receives `0` for that part.
- Placeholder, empty, or generic files receive little or no credit for the affected component.

## Part 1 - Data Audit, EDA & Business Understanding [20]

| Component | Marks |
|---|---:|
| Correct loading, joining, and schema understanding | 4 |
| Data-quality audit and treatment recommendations | 5 |
| Meaningful EDA and visual analysis | 6 |
| Churn-risk hypotheses grounded in evidence | 3 |
| Business memo clarity and prioritization | 2 |

## Part 2 - RFM Segmentation & Retention Strategy [20]

| Component | Marks |
|---|---:|
| Correct RFM feature creation | 5 |
| Segment design and justification | 5 |
| Use of non-RFM behavioural/support signals | 3 |
| Retention strategy and budget prioritization | 4 |
| Manual review cases and reasoning quality | 3 |

## Part 3 - Churn Prediction Model & Model Card [35]

| Component | Marks |
|---|---:|
| Correct feature preparation and leakage prevention | 7 |
| Baseline and stronger model implementation | 6 |
| Evaluation using suitable metrics | 6 |
| Threshold selection and business justification | 4 |
| Error analysis with specific customer examples | 5 |
| Feature importance/interpretability | 3 |
| Model card quality and ethical framing | 4 |

## Part 4 - FastAPI Churn Scoring Service & Reproducible ML Workflow [25]

| Component | Marks |
|---|---:|
| Working API structure and endpoints | 6 |
| Model loading and valid prediction response | 5 |
| Input validation and error handling | 4 |
| API tests | 3 |
| Reproducibility setup / Docker readiness | 3 |
| Monitoring and responsible-use plan | 4 |


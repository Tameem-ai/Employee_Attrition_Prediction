# Employee Attrition Prediction

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tameem-ai/Employee_Attrition_Prediction/blob/main/notebooks/employee_attrition_analysis.ipynb)

An end-to-end HR analytics project exploring employee attrition with statistical analysis, machine learning, and interactive dashboards. The project compares Logistic Regression and Decision Tree models and presents workforce insights in standalone HTML dashboards.

## Project highlights

- Analyzes 1,470 employee records, including 237 employees who left.
- Explores relationships between attrition and employee, role, compensation, and satisfaction factors.
- Compares Logistic Regression and Decision Tree classifiers.
- Includes precomputed model artifacts, evaluation results, predictions, and interactive dashboards.

### Selected model performance

| Metric | Score |
| --- | ---: |
| Accuracy | 86.05% |
| Precision | 61.54% |
| Recall | 34.04% |
| F1 score | 43.84% |
| ROC-AUC | 0.8115 |

Logistic Regression is the selected model. Its relatively low recall means it misses many employees who leave; accuracy alone should not be used to judge its usefulness.

## Repository layout

```text
.
├── data/
│   ├── raw/                 # Original employee attrition dataset
│   └── processed/           # Cleaned dataset
├── models/                  # Serialized Logistic Regression and Decision Tree models
├── notebooks/               # End-to-end analysis notebook
├── reports/
│   ├── dashboards/          # Standalone interactive HTML dashboards
│   ├── metrics/             # Statistical summaries and model evaluation
│   └── predictions/         # Model prediction exports
├── .gitignore
├── README.md
└── requirements.txt
```

## Dashboards

Open any dashboard in a web browser:

- [Combined employee attrition dashboard](reports/dashboards/employee_attrition_dashboard.html)
- [HR analytics dashboard](reports/dashboards/hr_analytics_dashboard.html)
- [Model performance dashboard](reports/dashboards/model_performance_dashboard.html)

## Run the analysis

The notebook uses Google Colab's upload and download helpers.

1. Open [`employee_attrition_analysis.ipynb`](notebooks/employee_attrition_analysis.ipynb) in Google Colab using the badge above.
2. Upload [`ibm_hr_employee_attrition.csv`](data/raw/ibm_hr_employee_attrition.csv) when prompted.
3. Run the notebook cells from top to bottom.

The notebook writes cleaned data to `data/processed/`, model files to `models/`, evaluation tables and predictions to `reports/`, and exported dashboards to `reports/dashboards/`.

The dependencies and versions used by the notebook are listed in [`requirements.txt`](requirements.txt).

## Data and responsible use

The repository includes the [IBM HR Analytics Employee Attrition dataset](data/raw/ibm_hr_employee_attrition.csv) and its [cleaned version](data/processed/employee_attrition_cleaned.csv). The observations are suitable for educational analysis, not for making decisions about real employees.

This is an educational prototype, not a validated employment decision system. The dataset is imbalanced, model recall is limited, and observed associations do not establish causation. The data and approach may encode bias; assess fairness and validate on appropriate independent data before any real-world use.

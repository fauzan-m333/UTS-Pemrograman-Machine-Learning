# Bank Customer Data Analysis & Machine Learning

Individual machine learning coursework by **Fauzan Mubarak.P**, Informatics Engineering, Institut Teknologi PLN.

## Overview

This academic project explores two supervised learning tasks: classifying bank customers' term deposit subscription decisions using Gaussian Naive Bayes and estimating account balances using Linear Regression.

## Dataset and methodology

- 45,211 observations and 17 columns.
- 80/20 train/test split (36,168 / 9,043 observations), stratified for classification.
- Exploratory data analysis, missing-value and duplicate checks, categorical encoding, numerical scaling, scikit-learn pipelines, and model evaluation.
- Call duration is excluded from both models. Classification uses 15 input features; regression uses 14.

## Results

These values are saved notebook outputs, not independently rerun results.

| Gaussian Naive Bayes | Score |
| --- | ---: |
| Accuracy | 84.52% |
| Precision (positive class) | 37.08% |
| Recall (positive class) | 46.41% |
| F1-score (positive class) | 41.23% |

| Linear Regression | Score |
| --- | ---: |
| MAE | 1,486.6445 |
| MSE | 9,337,688.8114 |
| RMSE | 3,055.7632 |
| R² | 0.0469 |

The target is imbalanced (88.3% negative class). Classification accuracy is below the majority-class baseline, and the regression model explains only about 4.69% of the test-set variance. The models are exploratory, not production-ready. Future work could compare baselines, address class imbalance, improve features and strengthen validation.

## Repository structure

```text
UTS-Pemrograman-Machine-Learning/
|-- README.md
|-- requirements.txt
|-- notebooks/
|   `-- 202431146_UTS_PM.ipynb
`-- reports/
    `-- 202431146_Fauzan Mubarak.P_UTS_PM_F.pdf
```

- [Machine learning notebook](notebooks/202431146_UTS_PM.ipynb) — code, saved metrics and visualizations.
- [Original academic report](reports/202431146_Fauzan%20Mubarak.P_UTS_PM_F.pdf) — original coursework report.

## Technologies

Python (original notebook metadata: 3.13.9), Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.

## Run locally

1. Clone or download the repository.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Obtain the original authorized `04_bank_customers.csv` and put it in `notebooks/` beside the notebook. It expects a semicolon-delimited CSV. The dataset is not included; its exact source and redistribution permissions have not been verified.
4. Launch Jupyter in `notebooks/`, open the notebook and run cells in order.

Dependencies are based on notebook imports, not a locked environment. Reproduction has not been tested.

## Author

[Fauzan Mubarak.P](https://github.com/fauzan-m333)

# COVID-19 Symptom Classification with k-Nearest Neighbours and Logistic Regression

k-nearest neighbours and logistic regression predict a COVID-19 test result from patient symptoms in a synthetic dataset.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project predicts a COVID-19 test result from patient symptoms in a synthetic dataset of 5,000 rows and 16 features. Numeric features are standardised and categorical features one-hot encoded inside a scikit-learn pipeline, and k-nearest neighbours (k = 5) is compared with logistic regression. On a stratified 70 / 30 split (1,500 test rows), k-NN reached accuracy 0.90 and ROC-AUC 0.96, and logistic regression reached 1.00 on both. Because the data is synthetic, the perfect score most likely reflects how the data was generated and should not be read as diagnostic performance. The source and licence of the dataset have not been verified.

## Problem statement

The task is binary classification: predict the COVID-19 test result of a patient from symptom features.

## Dataset

`covid19_patient_symptoms_diagnosis.csv` (synthetic): 5,000 rows, 16 features. The original source and licence have not been verified. The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Standardisation of numeric and one-hot encoding of categorical features in a scikit-learn pipeline.
- k-NN (k = 5) and logistic regression.

## Evaluation protocol

70 / 30 stratified split, `random_state=42` (1,500 test rows). Metrics: accuracy and ROC-AUC.

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| k-NN | Accuracy 0.90, ROC-AUC 0.96 | 18 |
| Logistic regression | Accuracy 1.00, ROC-AUC 1.00 | 20 |

Not re-run on 11 Dec 2026: the dataset file was not available in the checking environment. Results are from the saved run in Google Colab.

## Discussion and limitations

- The dataset is synthetic. A perfect logistic regression score most likely reflects how the data was generated and should not be read as diagnostic performance.
- The model is not intended for clinical use.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_covid_symptoms_knn_logistic_regression.ipynb` from top to bottom. The notebook reads `/content/covid19_patient_symptoms_diagnosis.csv` (Google Colab); adjust the path when running locally. Runs on a laptop CPU.

## Project structure

```
covid-symptoms-knn-logistic-regression/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_covid_symptoms_knn_logistic_regression.ipynb
├── data/
│   └── README.md
└── results/
    └── metrics.md
```

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The dataset is not included here; its licence has not been verified.

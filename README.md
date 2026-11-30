# Titanic Passenger Data Preprocessing

A data preparation pipeline for the Titanic passenger dataset. It turns the raw 891 x 12 table into a clean, numeric 577 x 10 table that is ready for a survival prediction model.

<p align="center">
  <img src="images/numerical-features-boxplot.png" alt="Boxplot of the numerical features before outlier removal" width="600">
</p>
## Overview
The Titanic dataset has one row per passenger (891 rows, 12 columns), with details such as class, sex, age, family size, fare and port of embarkation. The target column for a later model is `Survived` (0 = did not survive, 1 = survived). This project covers the preprocessing steps only. It does not train a model yet.

## Results
| Step | Rows x columns | Notes |
|------|----------------|-------|
| Raw data | 891 x 12 | Missing values: `Age` 177, `Cabin` 687, `Embarked` 2 |
| After missing value handling | 891 x 12 | No missing values left |
| After encoding | 891 x 10 | `Name`, `Ticket`, `Cabin` dropped; `Sex`, `Embarked` one-hot encoded |
| After outlier removal | 577 x 10 | 314 rows removed with the 1.5 x IQR rule |

Limitation: the IQR rule is strict for this data. `Parch` has an IQR of 0, so every passenger who traveled with a parent or child is removed. The scaler is also fit on the full dataset. For a model, fit it on the training split only.

## Approach
- Explore the data: shape, data types and missing values.
- Fill missing `Age` with the median and missing `Embarked` with the mode.
- Drop `Name`, `Ticket` and `Cabin`, then one-hot encode `Sex` and `Embarked`.
- Standardize `Pclass`, `Age`, `SibSp`, `Parch` and `Fare` with `StandardScaler`.
- Show the numerical features in a boxplot and remove outliers with the 1.5 x IQR rule.

## Project structure
```
titanic-data-prep/
├── data/
│   └── titanic.csv
├── images/
│   └── numerical-features-boxplot.png
├── notebooks/
│   └── titanic-data-preprocessing.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally
```bash
git clone https://github.com/anuragduttaind/titanic-data-prep.git
cd titanic-data-prep
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/titanic-data-preprocessing.ipynb
```

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter

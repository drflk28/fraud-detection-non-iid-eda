# Non-IID Analysis of the IEEE-CIS Fraud Detection Dataset

Exploratory data analysis of the [IEEE-CIS Fraud Detection](https://www.kaggle.com/c/ieee-fraud-detection) transaction data, followed by statistical tests that check whether data partitions defined by the `addr2` attribute are **non-IID** (a typical problem in distributed and federated learning).

## Key findings

- The merged dataset has 590,540 transactions and 434 columns; about 45% of all values are missing.
- The target is strongly imbalanced: 96.50% non-fraud vs 3.50% fraud (about 27.6 : 1).
- Splitting by the most frequent `addr2` values gives very unequal subsets (520,481 / 3,084 / 638 / 91 rows, plus 66,246 in `other`).
- **Prior probability shift:** the fraud rate differs between subsets, from 2.40% (`addr2 = 87`) to 13.95% (`addr2 = 96`) (chi-square test, p < 0.0001).
- **Covariate shift:** `TransactionAmt`, `card1` and `addr1` have significantly different distributions across subsets (Kruskal-Wallis test, p < 0.0001).
- Conclusion: the partitions show both covariate shift and prior probability shift.

![Class balance](images/isfraud_distribution.png)

![Correlation matrix](images/correlation_matrix.png)

![Comparison of subsets by addr2](images/subsets_comparison.png)

## Method

1. Load `train_transaction.csv` and `train_identity.csv` and merge them on `TransactionID`.
2. Overview of missing values and class balance.
3. Correlation matrix (50 numeric features with < 60% missing values, median imputation), mean absolute correlation and VIF.
4. Selection of five attributes: `TransactionAmt`, `card1`, `addr1`, `dist1`, `V279`.
5. Distribution analysis of the selected attributes.
6. Split into subsets by `addr2` (values 87, 60, 96, 32 and `other`).
7. Tests: chi-square (differences in P(y)), Kruskal-Wallis (differences in P(x)).

## Repository structure

```
.
├── notebooks/
│   └── fraud_eda_non_iid.ipynb   # full analysis
├── images/                       # figures produced by the notebook
├── requirements.txt
├── LICENSE
└── README.md
```

## How to run

The dataset is not included (see the competition's data rules). Download it from the [competition page](https://www.kaggle.com/c/ieee-fraud-detection/data) and put the CSV files into a `data/` folder.

```bash
git clone https://github.com/drflk28/<fraud-detection-non-iid-eda>.git
cd <fraud-detection-non-iid-eda>
pip install -r requirements.txt
export DATA_DIR=data          # Windows (PowerShell): $env:DATA_DIR="data"
jupyter notebook notebooks/fraud_eda_non_iid.ipynb
```

On Kaggle, add the competition dataset to a notebook and run it as is (the default `DATA_DIR` points to `/kaggle/input/competitions/ieee-fraud-detection`).

## Notes and limitations

- Code comments and printed output in the notebook are in Russian; the explanations between the cells are in English.
- Only the first 50 suitable numeric features are used in the correlation analysis, and the final five attributes are partly selected by hand.
- With several hundred thousand rows almost any difference is statistically significant; effect sizes would be a useful addition to the p-values.
- Subsets for `addr2 = 32` and `addr2 = 96` are small (91 and 638 rows), so their fraud rates are noisy.

## Tools

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, Seaborn

## Author

Darya Novikova, [@drflk28](https://github.com/drflk28)

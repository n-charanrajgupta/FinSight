# FinSight – Transaction Anomaly and Risk Intelligence Platform

## Dataset Investigation Report

**Phase:** 1 – Dataset Investigation  
**Dataset:** PaySim Synthetic Financial Transactions  
**Status:** Completed  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn

---

## 1. Project Overview

FinSight is a transaction anomaly and risk intelligence platform designed to investigate financial transactions, identify suspicious behaviour, assign risk levels, and explain why transactions may be considered unusual.

The first stage of the project focuses on understanding the dataset before performing data cleaning, feature engineering, or model development.

## 2. Dataset Description

The project uses the PaySim synthetic financial transaction dataset.

Dataset source: https://www.kaggle.com/datasets/ealaxi/paysim1

The dataset contains simulated financial transactions with transaction details, sender and receiver balances, transaction types, and fraud labels.

### Important columns

| Column | Description |
|---|---|
| `-Mstep` | Simulation time step |
| `type` | Transaction type |
| `amount` | Transaction amount |
| `nameOrig` | Sender account identifier |
| `oldbalanceOrg` | Sender balance before transaction |
| `newbalanceOrig` | Sender balance after transaction |
| `nameDest` | Receiver account identifier |
| `oldbalanceDest` | Receiver balance before transaction |
| `newbalanceDest` | Receiver balance after transaction |
| `isFraud` | Fraud label |
| `isFlaggedFraud` | Existing system fraud flag |

## 3. Target Variable Analysis

The target variable is `isFraud`.

- 0 represents legitimate transactions.
- 1 represents fraudulent transactions.

### Class distribution

| Class | Percentage |
|---|---:|
| Legitimate (0) | 99.870918% |
| Fraudulent (1) | 0.129082% |

### Finding

The dataset is highly imbalanced. Fraudulent transactions represent only approximately 0.129% of all transactions.

This means accuracy alone will not be a sufficient model evaluation metric.

Future model evaluation should consider precision, recall, F1-score, and PR-AUC.

## 4. Transaction Type Analysis

### Fraud percentage by transaction type

| Transaction type | Fraud percentage |
|---|---:|
| CASH_IN | 0% |
| CASH_OUT | 0.183955% |
| DEBIT | 0% |
| PAYMENT | 0% |
| TRANSFER | 0.768799% |

### Findings

- TRANSFER has the highest observed fraud percentage.
- CASH_OUT has the second-highest observed fraud percentage.
- No fraudulent transactions were observed in CASH_IN, DEBIT, and PAYMENT in the reported analysis.

These observations suggest that TRANSFER and CASH_OUT deserve closer investigation during rule development.

They do not establish that other transaction types can never be fraudulent.

### Average transaction amount by type

| Transaction type | Average amount |
|---|---:|
| CASH_IN | 168,920.24 |
| CASH_OUT | 176,273.96 |
| DEBIT | 5,483.67 |
| PAYMENT | 13,057.60 |
| TRANSFER | 910,647.01 |

TRANSFER has the highest average transaction amount among the transaction types.

## 5. Fraudulent vs Legitimate Transaction Amounts

The following results compare transaction amounts by fraud label.

| Measurement | Legitimate | Fraudulent |
|---|---:|---:|
| Mean amount | 178,197 | 1,467,967 |
| Median amount | 74,684.72 | 441,423.44 |

### Findings

- The average fraudulent transaction amount is approximately 8.24 times the legitimate transaction average.
- The median fraudulent transaction amount is also considerably higher.
- Transaction amount may be a useful feature for fraud investigation.

However, a large transaction should not automatically be classified as fraudulent. Transaction amount must be evaluated alongside other behavioural indicators.

## 6. Correlation Analysis

Correlation analysis was performed on numerical columns.

### Important findings

| Feature pair | Correlation |
|---|---:|
| oldbalanceOrg – newbalanceOrig | 0.998803 |
| oldbalanceDest – newbalanceDest | 0.976569 |
| amount – isFraud | 0.076688 |
| isFlaggedFraud – isFraud | 0.044109 |

### Interpretation

1. Sender balances before and after a transaction have a very strong positive correlation.
2. Receiver balances before and after a transaction also have a very strong positive correlation.
3. Transaction amount has a weak positive linear correlation with the fraud label.
4. The weak correlation between amount and fraud does not mean amount is useless. Earlier class-based analysis showed substantial differences in mean and median amounts.

Highly correlated features should be investigated during feature preparation. They should not automatically be removed.

The existing `isFlaggedFraud` column also requires careful treatment because it comes from an existing detection mechanism.

## 7. Outlier Investigation

The Interquartile Range (IQR) method was applied to the `amount` column.

### Results

| Measurement | Value |
|---|---:|
| Q1 | 13,389.57 |
| Q3 | 208,721.4775 |
| IQR | 195,331.9075 |
| Lower bound | -279,608.29125 |
| Upper bound | 501,719.33875 |
| Potential outliers | 338,078 |

### Findings

- Transactions above approximately 501,719.34 are potential upper-bound outliers under the IQR method.
- The lower boundary is negative, while transaction amounts are non-negative.
- A substantial number of transactions are identified as potential outliers.

These transactions should not automatically be deleted. High-value transactions may contain important information for fraud detection.

## 8. Time-Based Analysis

The dataset uses `-Mstep` as its time column.

In PaySim, each step represents one hour of simulated activity.

### Time range

| Measurement | Result |
|---|---:|
| Minimum step | 1 |
| Maximum step | 743 |
| Unique steps | 743 |
| Simulation duration | 743 hours |

This represents approximately 31 days of simulated activity.

### Transaction volume: First 10 steps

| Step | Transactions |
|---:|---:|
| 1 | 2,708 |
| 2 | 1,014 |
| 3 | 552 |
| 4 | 565 |
| 5 | 665 |
| 6 | 1,660 |
| 7 | 6,837 |
| 8 | 21,097 |
| 9 | 37,628 |
| 10 | 35,991 |

### Fraud counts: First 10 steps

| Step | Fraud count |
|---:|---:|
| 1 | 16 |
| 2 | 8 |
| 3 | 4 |
| 4 | 10 |
| 5 | 6 |
| 6 | 22 |
| 7 | 12 |
| 8 | 12 |
| 9 | 19 |
| 10 | 11 |

### Fraud percentages: First 10 steps

| Step | Fraud percentage |
|---:|---:|
| 1 | 0.590842% |
| 2 | 0.788955% |
| 3 | 0.724638% |
| 4 | 1.769912% |
| 5 | 0.902256% |
| 6 | 1.325301% |
| 7 | 0.175516% |
| 8 | 0.056880% |
| 9 | 0.050494% |
| 10 | 0.030563% |

### Findings

- Transaction volume increased considerably during steps 7–10.
- Step 4 had the highest fraud percentage among the first 10 steps.
- Higher transaction volume did not necessarily correspond to a higher fraud percentage.

This demonstrates why FinSight should monitor both transaction volume and fraud rate.

The reported observations cover only the first 10 steps and should not be generalised to the entire simulation.

## 9. Data Quality Checks

The investigation roadmap also includes:

- Dataset dimensions and structure.
- Missing-value investigation.
- Duplicate-record investigation.
- Unique values and category frequencies.
- Data types and descriptive statistics.

The detailed numerical results for these checks should be added from the notebook outputs before finalising the data-cleaning strategy.

No missing-value treatment or duplicate removal should be assumed at this stage.

## 10. Key Findings Summary

The investigation identified the following important patterns:

1. The dataset is highly imbalanced, with only 0.129082% fraudulent transactions.
2. TRANSFER has the highest observed fraud percentage among transaction types.
3. Fraudulent transactions have substantially higher mean and median amounts than legitimate transactions.
4. Sender and receiver balance columns show strong correlations.
5. The IQR method identified 338,078 potential amount outliers.
6. Transaction volume and fraud percentage vary over simulation time.
7. Transaction amount, transaction type, account balances, and time-based behaviour are potential inputs for further investigation.

## 11. Limitations

- PaySim is a synthetic dataset, not a direct representation of real customer transactions.
- Observed fraud patterns may reflect the simulation's assumptions.
- High transaction amounts do not independently establish fraud.
- Class imbalance creates challenges for model training and evaluation.
- Correlation does not establish causation.
- Existing fraud flags require careful consideration to avoid target leakage or reproducing an existing detection mechanism.

## 12. Conclusion

The dataset investigation provides a foundation for developing FinSight's transaction intelligence and risk detection components.

The next stage will focus on data quality validation, cleaning decisions, feature preparation, and leakage-safe model development.

The findings from this phase will guide the design of the rule-based detection engine and machine learning models.
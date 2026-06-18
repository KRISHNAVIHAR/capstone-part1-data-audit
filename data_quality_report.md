# Data Quality Report

## Overview

A comprehensive audit was performed across all datasets provided for the D2C Customer Churn Intelligence project.

Datasets Audited:

* customers.csv
* orders.csv
* support_tickets.csv
* web_events_snapshot.csv
* churn_labels.csv
* intervention_history.csv
* rfm_modeling_snapshot.csv

---

## Dataset Summary

| Dataset              |  Rows | Columns |
| -------------------- | ----: | ------: |
| Customers            |  2400 |       9 |
| Orders               | 10009 |      10 |
| Support Tickets      |  1921 |       8 |
| Web Events           |  2400 |      10 |
| Churn Labels         |  2400 |       4 |
| Intervention History |  2400 |       5 |
| Modeling Snapshot    |  2400 |      29 |

---

## Missing Value Assessment

### Customers Dataset

| Column       | Missing Values |
| ------------ | -------------: |
| loyalty_tier |           1386 |
| skin_type    |            401 |

Observations:

* loyalty_tier missing values likely represent customers who are not enrolled in the loyalty program.
* skin_type missing values indicate incomplete profile information.

Recommended Treatment:

* Create a separate category called "Not Enrolled" for loyalty_tier.
* Retain missing skin_type values as a separate category where appropriate.

---

### Orders Dataset

| Column | Missing Values |
| ------ | -------------: |
| rating |             80 |

Observations:

* Missing ratings likely correspond to orders without customer reviews.

Recommended Treatment:

* Do not remove affected records.
* Treat missing ratings as unavailable customer feedback.

---

## Duplicate Assessment

No exact duplicate rows were identified across any dataset.

However, the orders dataset contains 12 order IDs ending with "_DUP".

Examples:

* ORD008249_DUP
* ORD002124_DUP
* ORD002862_DUP

Recommended Treatment:

* Review duplicate-like transactions before production deployment.
* Exclude only if confirmed as duplicated business events.

---

## Join Integrity Assessment

Customer coverage was validated across datasets.

| Dataset         | Unique Customers |
| --------------- | ---------------: |
| Customers       |             2400 |
| Orders          |             2400 |
| Web Events      |             2400 |
| Churn Labels    |             2400 |
| Support Tickets |             1247 |

Observations:

* All customers have order records.
* All customers have churn labels.
* Support tickets exist for a subset of customers.

No major join-integrity issues were identified.

---

## Data Leakage Assessment

A total of 1,872 order records occur after the modeling snapshot date (2025-09-30).

Risk:

Using post-snapshot information during feature engineering would introduce target leakage and inflate model performance.

Recommended Treatment:

Only information available on or before the snapshot date should be used for modeling.

---

## Train / Validation / Test Split Review

| Split      | Customers |
| ---------- | --------: |
| Train      |      1728 |
| Validation |       336 |
| Test       |       336 |

Churn Rates:

| Split      | Churn Rate |
| ---------- | ---------: |
| Train      |     46.99% |
| Validation |     43.75% |
| Test       |     50.00% |

The splits are reasonably balanced and suitable for predictive modeling.

---

## Key Risks

1. Post-snapshot data leakage.
2. Loyalty-tier missingness.
3. Duplicate-like transactions.
4. Sparse support-ticket coverage.
5. Skewed behavioral variables such as recency and monetary value.

---

## Conclusion

Overall data quality is strong. The primary concern is preventing leakage from post-snapshot transactions. Apart from limited missing values and duplicate-like order identifiers, the datasets are suitable for customer segmentation, churn analysis, and predictive modeling.

# D2C Customer Churn Intelligence Project - Part 1

## Overview

This repository contains Part 1 of the D2C Customer Churn Intelligence & Retention API Capstone Project.

The objective of this phase is to understand the business problem, assess data quality, perform exploratory data analysis (EDA), and identify customer churn-risk patterns before building predictive models.

---

## Repository Contents

| File                   | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| eda_audit.ipynb        | Complete data audit and exploratory analysis notebook |
| data_quality_report.md | Data quality assessment and recommendations           |
| business_memo.md       | Business recommendations and investigation priorities |

---

## Dataset Used

The analysis uses the following datasets:

* customers.csv
* orders.csv
* support_tickets.csv
* web_events_snapshot.csv
* churn_labels.csv
* intervention_history.csv
* rfm_modeling_snapshot.csv

Snapshot Date:

```text
2025-09-30
```

Important:

All analysis follows the project requirement that only information available on or before the snapshot date is used for business interpretation and future modeling.

---

## Key Findings

The analysis identified several strong churn indicators:

1. High purchase recency (long time since last purchase)
2. Low purchase frequency
3. Low historical spending
4. Reduced website/app engagement
5. Limited product-category diversity

Churned customers consistently showed:

* Longer purchase inactivity
* Lower website engagement
* Lower spending levels
* Fewer purchases
* Reduced product exploration

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

---

## How to Run

1. Open `eda_audit.ipynb`
2. Upload project datasets into the expected directory structure
3. Run notebook cells sequentially
4. Review generated charts, findings, and business recommendations

---

## Author

Capstone Project Submission

Part 1: Data Audit, EDA & Business Understanding

# Customer Churn Analysis

## Project Overview
Analysis of customer churn patterns across 64,374 customers using SQL and Power BI.
The overall churn rate is 47.4% — this project identifies the key drivers behind
customer churn and flags at-risk customers before they leave.

---

## Key Findings
- 47.4% overall churn rate — nearly 1 in 2 customers lost
- Customers with 5+ support calls churn at 60.9% vs 25.5% for those with fewer
- Payment delay is the strongest predictor of churn (correlation +0.557)
- Monthly contract customers churn at 51.6% vs 44% for quarterly
- Female customers churn at 55% vs 38.6% for male customers
- 602 active customers currently flagged as high risk

---

## Tools Used
- SQL — data querying and analysis via Jupyter Notebook (SQLite)
- Powerpoint — dashboard and visualisations
- CSV — raw dataset

---

## Project Structure

    customer-churn-analysis/
    ├── data/
    │   └── customer_churn_datasettestingmaster.csv
    ├── notebooks/
    │   └── customer_churn_sql.ipynb
    ├── outputs/
    │   ├── customer_churn_analysis.pptx
    │   └── customer_churn_mysql.sql
    └── README.md

---

## SQL Queries Covered
1. Overall churn rate
2. Average age of churned vs retained customers
3. Support calls vs churn rate
4. Churn rate by contract length
5. Churn rate by subscription type
6. Churn rate by gender
7. Churn rate by age group
8. Key metrics — churned vs retained
9. Payment delay buckets
10. Contract length x subscription type cross segment
11. High risk active customers
12. Churn rate by tenure segment
13. Full summary dashboard

---

## How to Run
1. Download or clone this repository
2. Install Jupyter if you do not have it
3. Place the CSV in the same folder as the notebook
4. Open customer_churn_sql.ipynb
5. Run all cells from top to bottom

---

## Dataset
64,374 customer records with 12 features including age, gender, tenure,
usage frequency, support calls, payment delay, subscription type,
contract length, total spend, last interaction, and churn status.

---

## Key Business Questions Answered
- What is the overall churn rate?
- Does the number of support calls predict churn?
- At what payment delay threshold does churn risk become critical?
- Which contract type retains customers best?
- Is there a churn difference between male and female customers?
- Which customers are currently at risk of churning?

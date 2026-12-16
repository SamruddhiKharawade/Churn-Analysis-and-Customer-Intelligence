# Customer Churn Analysis & Customer Intelligence

## Overview

This project focuses on analyzing customer churn behavior and understanding the factors that influence customer retention and revenue loss.

Using Python, Pandas, NumPy, SQLite, Matplotlib and Seaborn, the project explores customer, subscription and support data to identify churn patterns, evaluate subscription performance, and derive meaningful business insights.

The objective is to understand why customers leave, identify potential churn risks, and highlight opportunities to improve customer retention.

## Objectives

- Calculate overall customer churn and retention rates.
- Analyze churn across different subscription plans and states.
- Evaluate revenue at risk due to customer cancellations.
- Understand customer subscription patterns and tenure.
- Examine the relationship between customer support escalations and churn.
- Identify customers with different levels of churn risk.

## Tools & Technologies

- **Python** – Data analysis and manipulation
- **Pandas** – Data cleaning, transformation, merging and aggregation
- **NumPy** – Feature engineering and numerical operations
- **SQLite** – Database management and data extraction
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization and correlation analysis

## Dataset Structure

The project uses three interconnected database tables:

| Table | Description |
|---|---|
| `db_customer` | Customer demographics, state, country and personal details |
| `db_subscription` | Subscription type, plan, contract, charges, cancellation details and churn score |
| `db_support` | Customer complaints, escalations and CSAT scores |

The tables are connected using `customerid`.

## Project Workflow

### 1. Data Import & Database Exploration
- Connected to the SQLite database.
- Extracted individual tables into Pandas DataFrames.
- Explored table structures, column names and data types.
- Inspected records and missing values.

### 2. Data Cleaning & Preprocessing
- Renamed columns for better readability.
- Removed irrelevant columns.
- Converted date columns into appropriate datetime formats.
- Standardized inconsistent gender values.
- Handled missing country values using existing state-country mappings.
- Removed unnecessary columns from the support dataset.
- Identified duplicate customer records in support data.

### 3. Data Integration
- Merged customer, subscription and support datasets using `customerid`.
- Used LEFT JOIN operations to retain subscription records.
- Checked duplicate records and DataFrame dimensions before and after merging.
- Created a consolidated dataset for further analysis.

### 4. Feature Engineering

Created additional features to support analysis:

- **Churn Flag:** Identified churned customers using cancellation dates.
- **Customer Tenure:** Calculated the number of days customers used the service.
- **Complaint Count:** Calculated customer complaint frequency.
- **Churn Risk:** Categorized customers into Low, Medium and High risk using churn scores.
- **Cancellation Month:** Extracted cancellation months for trend analysis.

### 5. Exploratory Data Analysis (EDA)

Performed analysis to investigate:

- Overall churn rate and retention rate.
- Churn rate by subscription plan.
- Churn distribution across states.
- Average Revenue Per User (ARPU).
- Average customer tenure.
- Revenue at risk due to churn.
- Customer support escalation rate.
- Average complaints per customer.
- Correlation between support escalations and customer churn.

### 6. Data Visualization

Used Matplotlib and Seaborn to create:

- Monthly Churn Trend
- Churn Rate by Plan Type
- Churn Rate by State
- Correlation Heatmap
- Pivot Table Analysis

## Key Findings

The analysis produced the following results on the available dataset:

| KPI | Result |
|---|---:|
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Average Revenue Per User (ARPU) | 18.85 |
| Average Customer Tenure | 1,452 days |
| Revenue at Risk | 73.94 |
| Support Escalation Rate | 19.05% |
| Average Complaints per User | 0.43 |

### Important Observations

- The Basic subscription plan recorded the highest churn rate at 60%.
- Premium subscribers had the lowest churn rate at 14.29%.
- Standard subscribers recorded a churn rate of 22.22%.
- A positive correlation of 0.77 was observed between support escalations and churn.
- Customer churn was also examined across different geographical states.

These findings highlight the importance of subscription-level analysis and customer support experience in understanding churn behavior.

## Business Applications

The analysis can help businesses:

- Identify subscription plans with higher customer churn.
- Monitor customers who are at risk of cancellation.
- Investigate customer support issues that may contribute to churn.
- Understand revenue exposure from customer cancellations.
- Develop targeted customer retention strategies.

## Limitations

- The available dataset contains a small sample of 21 subscription records, so findings should be treated as exploratory rather than representative of a larger customer population.
- Correlation does not establish causation.
- Revenue at risk is calculated using monthly charges associated with churned customers, not total lifetime revenue lost.
- Churn risk categories are based on predefined churn-score thresholds.

## Conclusion

This project demonstrates an end-to-end customer churn analysis workflow, covering database exploration, data cleaning, feature engineering, data integration, exploratory analysis and visualization.

It helped develop practical skills in Python-based data analytics while translating customer data into meaningful business insights.

---

**Project Category:** Data Analytics | Exploratory Data Analysis | Customer Intelligence

**Author:** [Your Name]

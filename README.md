# Telecom-Customer-churn-Analysis
An interactive Power BI dashboard analyzing telecom customer churn, customer demographics, contract types, tenure, monthly charges, and customer retention patterns.

## Project Overview

This project focuses on analysing customer churn in the telecommunications industry using Microsoft Power BI.

The objective is to understand customer behaviour, identify factors associated with customer churn and provide meaningful insights that can help businesses improve customer retention.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning
- Data Modeling
- Data Visualization

## Dataset Description

The dataset contains customer-level information, including:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Multiple Lines
- Internet Service
- Contract
- Monthly Charges
- Total Charges
- Churn

## Key Business Questions

- What is the total number of customers?
- How many customers have left the company?
- What is the customer churn rate?
- Which contract types have higher customer churn?
- How does customer tenure relate to churn?
- What customer characteristics are associated with churn?

## Dashboard Features

- Total customers KPI
- Churned customers KPI
- Customer churn rate
- Customer demographics analysis
- Contract type analysis
- Customer tenure analysis
- Internet service analysis
- Customer retention insights

## DAX Measures

Examples of measures developed for the analysis:

Total Customers

Total Customers = COUNTROWS('Telecom')

Female Customers

Female Customers =
CALCULATE(
    COUNTROWS('Telecom'),
    'Telecom'[Gender] = "Female"
)

Male Customers

Male Customers =
CALCULATE(
    COUNTROWS('Telecom'),
    'Telecom'[Gender] = "Male"
)

Churned Customers

Churned Customers =
CALCULATE(
    COUNTROWS('Telecom'),
    'Telecom'[Churn] = "Yes"
)

Customer Churn Rate

Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
) * 100

## Project Workflow

1. Imported the telecom customer dataset into Power BI.
2. Cleaned and transformed the data using Power Query.
3. Created DAX measures for customer KPIs.
4. Analysed customer demographics and service information.
5. Designed an interactive one-page dashboard.
6. Identified customer churn patterns.

## Dashboard Preview
"Telecom Churn Dashboard = (https://drive.google.com/file/d/1WMq0YHmbwI8d0Ww73qkT7WCpSXGDk1FJ/view?usp=drive_link)

## Key Learnings

- Improved Power BI dashboard development skills.
- Practised DAX calculations and measures.
- Learned data transformation using Power Query.
- Developed customer churn analysis skills.
- Improved understanding of customer retention metrics.

## Project Files

- Power BI dashboard file (https://youtu.be/oRUzlesi1fo)
- Dashboard screenshot (.png)

## Conclusion

This project demonstrates practical knowledge of Power BI, DAX, data transformation, customer analytics and business intelligence reporting.

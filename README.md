# Bank Customer Churn Analysis | Power BI

## Overview
An analysis of customer churn in a bank, built entirely in Power BI.
This is a practice dataset, not data from a real bank.

## Dashboard Preview

### Home Page
![Home page](images/Home_buton.png)

### Dashboard 1: Customer Profile
![Customer profile dashboard](images/Dashboard%201.png)

### Dashboard 2: Churn Analysis
![Churn analysis dashboard](images/Dashboard%202.png)

## Objective
To understand which customers are leaving and what warning signs
the data shows.

## Tools Used
- Power BI Desktop
- Power Query (data cleaning and transformation)

## Data Preparation
- Loaded the Bank_Churn CSV file
- Changed CustomerId to text so it is not used in calculations
- Removed the Surname column
- Checked column profiles for errors
- Grouped credit scores into Approved, Consider and Risky
  (custom categories for this project)
- Created age bins to compare age groups

## Dashboard Pages
- Home: navigation page
- Dashboard 1: customer profile (credit category, cards by gender,
  salary, credit score, tenure) with Geography and activity slicers
- Dashboard 2: churn analysis (exits, balance, salary, tenure,
  credit card and activity status)

## Key Findings
- 20.37% of customers have exited
- Exited customers had a higher average balance (about 91K vs 73K)
- About 64% of exited customers were inactive members
- Around 1 in 5 credit card holders still left
- Average salary and tenure are similar for exited and retained customers

## Suggestion
The warning signs are strong and worth investigating. More data, such
as customer feedback, complaints, transaction activity and reasons for
closing accounts, is needed to find the cause.

## How to Use
Open the .pbix file in Power BI Desktop and use the slicers to explore.

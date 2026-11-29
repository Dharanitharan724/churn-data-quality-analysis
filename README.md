# Customer Churn: A Quick Data Check

Data Analytics internship, Task 1: Data Quality and Exploratory Analysis (EdVyro).

## Question
Which customers should the team check in with first to help reduce churn?

## What I did
1. **Profiled the data:** data types, missing values, duplicates, impossible values and outliers.
2. **Cleaned and validated it** with a documented log. The data was already clean: no missing values, duplicates or outliers, and TotalCharges equals TenureMonths x MonthlyCharges in every row.
3. **Looked at the results:** summary statistics, distributions, and churn by contract type and support tickets.

## Key findings (15 customers)
- Overall churn rate: 46.7%
- All 7 Month-to-Month customers churned (100%). None of the 8 customers on One Year or Two Year plans churned.
- All 5 customers with 4 or more support tickets churned.

## Takeaway
Check in with Month-to-Month customers first, especially those with 4 or more support tickets, and offer help such as explaining the One Year plan.

**Keep in mind:** with only 15 customers, these rates could change a lot with more data. This shows a pattern, not that the contract or tickets caused churn.

**Next step:** contact some Month-to-Month customers and compare their 90-day churn with a similar group that was not contacted. Repeat with a larger dataset.

## Files
- `churn_analysis.ipynb`: full analysis with outputs
- `customer_churn.csv`: dataset used

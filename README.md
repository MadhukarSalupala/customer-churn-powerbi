# Customer Churn Analysis (Power BI)

Who is leaving, which groups churn most, and who is at risk?

![Overview](overview.png)
![High risk customers](high_risk.png)

## Data
IBM sample Telco Customer Churn dataset (fictional company), 7,043 customers.

## Work done
- Power Query: replaced 11 blank TotalCharges (new customers) with 0, added tenure groups
- DAX: total customers, churned customers, churn rate, monthly revenue at risk
- Two report pages with slicers

## Key findings
- Overall churn rate: 26.54%
- Month-to-month contracts: 42.71% vs 2.83% for two-year
- First 12 months: 47.44%
- Fiber optic: 41.89% vs 18.96% for DSL
- 970 current customers flagged high risk (47,785 monthly charges)

## Recommendations
Test yearly-contract offers, first-year check-ins, and a fiber pricing and quality review.

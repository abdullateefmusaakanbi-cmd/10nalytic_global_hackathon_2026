### Financial Fraud Detection Analysis
----------------------------------------------
This report covers how the fraud dataset was prepared, modelled, and measured in Power BI, what the dashboard shows, and outcome of the analysis.
The report consists of two visualization pages prepared with **POWER BI.**  
There are several analytical processes/steps that were followed to ensure end-to-end Data analytics project in this work.
---------------------------------------------

**1. Data Cleaning in Power Query**
--------------------------------------------
The source file held 100,000 transactions across 43 fields. Power Query loads each table from a folder path, sets the data types,
and applies the cleaning rules below:

- Data types were set on every column. Dates, amounts, and flags are typed as dates, numbers, or whole numbers, so calculations and sorting behave correctly.
- Two fields were removed. The original day-of-week and weekend fields disagreed with the transaction timestamp on most rows (every row for day-of-week,
57% for weekend). Replacement fields were calculated from the timestamp instead.
- Blank browser values were labelled. 41.7% of browser fields are blank because ATM and POS terminals have no browser. These were labelled
  "Not applicable (ATM/POS)" instead of being left empty.
- Grouping columns were created. Amount bands, hour bands, distance-from-home bands, spend-versus-average bands, account-age bands, age bands, and credit-score
  bands were added so visuals can group transactions consistently.
- A conflict flag was added. 139 fraud records have a fraud type that contradicts the card-present flag. They were kept and flagged, so the team can see the
  effect of excluding them.
- Checks were run. The data has no duplicate transaction IDs and no zero or negative amounts.
- Duplicate and redundant fields were removed. A duplicate fraud flag was dropped, and the card ID (one-to-one with the customer ID) was moved to the customer table.


**2. Data Modelling and Relationships**
---------------------------------------
The model follows a star schema, with one fact table at the centre and three dimension tables around it.

|Relationship | Type | Purpose |
|-------------|------|----------|
| fact_transactions[customer_id] → dim_customer[customer_id]| Many to one | Filter transactions by customer gender, age, state, and credit score|
| fact_transactions[merchant_id] → dim_merchant[merchant_id] | Many to one | Filter transactions by merchant category and country|
| fact_transactions[transaction_date] → dim_date[Date] | Many to one | Analyse by month, quarter, and weekday |

![image alt](https://github.com/abdullateefmusaakanbi-cmd/10nalytic_global_hackathon_2026/blob/28e74ac19ec797584173604b955b6e15265c0f88/Screenshot%202026-11-30%20153156.png)

Filters flow from the dimension tables to the fact table, so a slicer such as Merchant Category or Customer Gender narrows every visual on the page.
dim_date is marked as the date table, which lets time-based measures, such as month-over-month change, work correctly. dim_merchant also contains country
and domestic flags that duplicate columns in the fact table. These were hidden in the merchant table so that visuals use one version only.


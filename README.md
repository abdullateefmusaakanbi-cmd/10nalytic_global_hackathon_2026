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

![image alt](https://github.com/abdullateefmusaakanbi-cmd/10nalytic_global_hackathon_2026/blob/2423d83c0efb20c72db9fe53e6038ef5912b4e82/images/Screenshot%202026-11-30%20153156.png)

Filters flow from the dimension tables to the fact table, so a slicer such as Merchant Category or Customer Gender narrows every visual on the page.
dim_date is marked as the date table, which lets time-based measures, such as month-over-month change, work correctly. dim_merchant also contains country
and domestic flags that duplicate columns in the fact table. These were hidden in the merchant table so that visuals use one version only.

**3. Measures and How They Help**
---------------------------------
Measures are calculated on demand, so every visual responds to the slicers. The main measures are:
- Total Transactions and Fraud Transactions count the records and are the base for most other measures.
- Fraud Rate is fraud transactions divided by all transactions. This is the most important measure, because raw counts rise with volume and can mislead.
- Total Transaction Value and Fraud Transaction Value show money at risk, which differs sharply from counts.
- Fraud Loss totals the amount actually lost after recovery.
- Customers with Fraud and % Customers with Fraud show how many customers were affected. This is different from the number of fraud cases.
- Foreign Fraud Rate, Domestic Fraud Rate, and Foreign vs Domestic Multiple compare risk by where the merchant is located.
- High-Risk Country Share of Fraud shows how much fraud comes from the four countries flagged as high risk.
- Night Fraud Rate (00–05) isolates the period with the highest risk.
- Fraud Rate MoM Change (pts) shows whether the rate is rising or falling from one month to the next.
- Fraud Alert Status labels each category as Normal, Elevated, or High, based on its fraud rate. It gives analysts a simple triage signal.

**4. Insights and Their Role in Fraud Detection**
-------------------------------------------------
- **Volume and value.** The dataset has 100,000 transactions worth $12.69M, with 2,055 fraud cases (2.1%) worth $349.2K. Fraud transactions average $169.93, against $126.87 for all transactions. Fraud therefore tends to involve larger amounts, and value-based alerts should be set alongside rate-based ones.
- **Customers affected.** 1,715 customers (21.4%) have at least one fraud case. That is about one in five, so fraud is widespread across the customer base. Each affected customer averages 1.2 cases, so most victims experience a single event. Customer-level alerts and card-reissue processes therefore matter as much as transaction-level rules.
- **Monthly and quarterly pattern.** The monthly line stays between about 153 and 200 cases, with a peak in October. Quarterly counts are 506, 480, 519, and 550. Q4 is about 15% higher than Q2. This trend view tells the team when to expect more fraud and when to add review capacity.
- **New accounts carry the highest rate.** The account-age bar chart counts cases, and older accounts dominate because most customers have held their accounts for years. The rate view tells a different story: accounts aged 31–90 days run at 5.1%, and accounts aged 0–30 days at 4.3%. Across all accounts aged 0–90 days, the rate is 4.9%, more than twice the overall rate. Accounts older than one year sit at about 1.5–1.9%.
- **Where fraud is concentrated.** Online Retail accounts for 446 cases, 22% of all fraud. It is the only category flagged Elevated, with a fraud rate of 3.3%. Travel & Airlines (193 cases, 2.9%) and Entertainment & Streaming (146 cases, 2.5%) follow. These three categories together account for 38% of fraud.
- **Foreign risk.** Foreign transactions run at 3.4%. The category table shows Online Retail and Travel & Airlines both at 5.4% foreign, which is the highest in the table.
- **Night activity.** Night transactions (00:00 to 05:59) run at 5.35%, more than double the overall rate. The categories with the highest night rates are Travel & Airlines (8.1%), Online Retail (8.0%), and Electronics (7.5%).
- **Which age groups hold the most fraud value.** The age chart answers a different question from the rate charts. The 45–54 group has the largest fraud value ($98.6K), followed by 35–44 ($91.9K) and 25–34 ($58.4K). The fraud rate is nearly flat across age groups, between 1.9% and 2.2%. The chart therefore shows where the money is, not where the risk is higher, and the team should avoid reading it as a risk ranking.
- **Trends.** The screenshots show the fraud rate at 2.1%, which is stable across the year with no sustained rise. Month-to-month movement is within normal variation.
- Risk flags by category. High-risk country share is highest in Hotel & Lodging (38%), Auto & Transportation (38%), and Utilities & Telecom (38%), though Utilities has only 24 cases, so that figure is less reliable.

![image alt](https://github.com/abdullateefmusaakanbi-cmd/10nalytic_global_hackathon_2026/blob/bbe9baed77142ac0ed00117464e00be862724c8a/images/Screenshot%202026-11-30%20154455.png)

![image alt](https://github.com/abdullateefmusaakanbi-cmd/10nalytic_global_hackathon_2026/blob/52e17bebf513fd8588d7754605ca3a9acfe5401f/images/Screenshot%202026-11-30%20155031.png)

The fraud report does not contain any environmental data, so the decisions below link the two themes through the card lifecycle, which the report does cover. The environmental benefits are directional. Quantifying them would need inputs the dataset lacks, such as card manufacturing and courier emissions per replacement.




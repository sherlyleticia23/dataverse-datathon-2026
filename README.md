# Lululime: Reduce, Reuse, Revenue
**USS x WiDS Dataverse Datathon 2026** · Team *CSV You Later!*

These Google Colab notebooks contain the code I used to clean and analyze the case datasets for the Dataverse Datathon. I cleaned the data in **Python (Pandas)** and made the charts with **Seaborn**.

## The case
Lululime is an activewear retailer. In March 2024, a cheaper competitor opened across the street. Lululime responded with a loyalty rewards program (June 2024) and free repairs (April 2025), and leadership was considering cutting the repair service. Our question was:

> **Which initiative actually brings customers back and keeps them?**

## Datasets
| File | Contents |
|---|---|
| `sales.csv` | Transactions: dates, quantities, prices, loyalty activity |
| `items.csv` | Merchandise categories, production costs, repair services |
| `customers.csv` | Customer information and loyalty membership |

The raw datasets came from the competition organizers and are not included in this repo.

## Notebooks
| Notebook | What it does |
|---|---|
| `CUSTOMERS_CLEANED_Dataverse_Datathon.ipynb` | Cleans `customers.csv` for the customer and retention analysis |
| `Dataverse_Datathon_2026.ipynb` | Cleans and joins `sales.csv` and `items.csv`, then analyzes revenue trends and profit margin before and after the competitor opened |
| `Membership_Tier_Analysis.ipynb` | Compares repair customers by loyalty tier (Bronze, Silver, Gold) |
| `Predictive_Business_Model.ipynb` | Regression model forecasting FY2027 revenue, ARR, and profit |

## How the data was cleaned (Python / Pandas)
- **Removed 1,016 duplicate rows** from `sales.csv`. These were exact copies that would have counted the same sale twice.
- **Formatted dates** and reviewed missing values.
- **Classified items** in `items.csv` as merchandise or repair services.
- **Joined** `sales.csv` and `items.csv` on the shared `item_id` column, linking each transaction to its product category and production cost.

## Visualizations (Seaborn)
- Monthly revenue trend, November 2022 to 2026
- Repair customers' revenue by loyalty tier
- Cost and estimated profit shares before and after the competitor opened (March 15, 2024)

## Key findings
- **Estimated profit margin fell from 62.49% to 57.36%** after the competitor opened.
- **Free repairs reach high-value shoppers.** Gold members generated the most revenue among repair customers ($6.80M).
- **Repairs cost less than loyalty rewards.** Loyalty redemptions took 4.77% of post-entry revenue, compared with 1.13% for free repairs.
- **The forecast is positive.** The model projects FY2027 ARR up 7.64% ($511K) and profit up 7.85% ($306K).

Estimated Profit = Net Revenue − Production Costs − Repair Costs − Loyalty Redemptions

## Recommendation
1. Keep free repairs
2. Add an "Exchange for new" program for broken gear
3. Don't expand loyalty points perks
4. Promote repairs in store and on the website
5. Pilot the exchange program for 3 months before a full rollout

## Tools
Python · Pandas · Seaborn · Google Colab

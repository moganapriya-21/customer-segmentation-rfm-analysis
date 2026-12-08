# customer-segmentation-rfm-analysis
Customer segmentation using RFM analysis with Python (Pandas, Matplotlib, Seaborn)

## Problem Statement
Understand customer purchasing behavior, segment customers, identify the most valuable groups and suggest marketing strategies.

## Dataset
Superstore Sales Dataset (Kaggle: rohitsahoo/sales-forecasting)
- 9,800 rows, 18 columns, 793 customers, 4,922 orders
- Date range: 2015-01-03 to 2018-12-30

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Data Cleaning
- 0 duplicate rows
- Order Date and Ship Date converted to datetime (dd/mm/yyyy)
- 11 missing Postal Codes (all Burlington, Vermont) filled with 05401 (assumed value; not used in analysis)

## Methodology
RFM analysis (Recency, Frequency, Monetary) with 1-5 quintile scores, grouped into 5 segments: Champions, Loyal, At Risk, Potential, Lost.

## Key Insights
1. Champions + Loyal = 40.7% of customers and 57.6% of revenue.
2. Champions are 15.4% of customers but give 28.3% of revenue.
3. At Risk customers give 21.6% of revenue but have not purchased for ~227 days on average.
4. Top 20% of customers contribute 48.3% of revenue.
5. Lost customers are 22.7% of customers but only 7.9% of revenue.
6. Consumer customer type and West region lead in total sales.

## Marketing Suggestions
- Champions: loyalty program, early access, referral rewards
- Loyal: bundle and upsell offers
- At Risk: "We miss you" email with a time-limited discount (top priority)
- Potential: welcome offers, free-shipping threshold to drive repeat purchases
- Lost: low-cost win-back email

## Visualizations
![Segment share](images/chart1_segment_share.png)
![Frequency vs Monetary](images/chart2_freq_monetary.png)
![Region sales](images/chart3_region_sales.png)
![Spend distribution](images/chart4_spend_distribution.png)
![Segment pie](images/chart5_segment_pie.png)

## Files
- `notebook` : full analysis code
- `data/` : dataset and RFM output
- `images/` : charts

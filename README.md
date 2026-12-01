# Superstore sales dashboard (Power BI)

Interactive Power BI dashboard that analyzes four years of retail sales (2015-2018) by time, product, category, region and customer.

![Dashboard](dashboard.png)

## Dataset
Superstore Sales dataset from Kaggle: 9,800 order lines, 4,922 orders and 793 customers.

## Tools
Power BI Desktop, Power Query (data cleaning), DAX (measures)

## What I did
- Cleaned the data in Power Query: fixed data types and parsed day/month/year dates.
- Created DAX measures: Total Sales, Total Orders, Total Customers, Average Order Value.
- Built a dashboard with KPI cards, a monthly trend, top sub-categories, category share, top customers and filters for date, region and segment.

## Key findings
- Sales fell in 2016 (459K) and then grew to 600K in 2017 and 722K in 2018.
- November and December are the strongest months.
- West is the largest region (710K), South the smallest (389K).
- Phones (328K) and Chairs (323K) are the top sub-categories.
- Technology is the largest category (36.6% of sales).

## Files
- `superstore-dashboard.pbix`: Power BI file
- `dashboard.png`: dashboard screenshot

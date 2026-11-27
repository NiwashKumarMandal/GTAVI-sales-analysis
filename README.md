# GTA VI Sales Dashboard (Power BI)

An interactive 4-page Power BI report analysing GTA VI sales, regional performance and player engagement: 10,000 transactions, 5,000 customers, 27 cities across 6 regions.

> **Data note:** The dataset is AI-generated (synthetic), not real sales data. This project demonstrates dashboard design and analysis skills, not real sales performance.

## Dashboard pages

| Page | What it answers |
|---|---|
| **Overview** | How much did we sell, when, and how healthy are orders? |
| **Platform and Sales Analysis** | Which platforms, editions, channels and payment methods drive revenue? |
| **Regional Sales Analysis** | Which regions and cities perform best? |
| **Player Engagement & Gaming Insights** | How do players spend their time, by mode, mission and age group? |

![Overview](Overview.png)
![Platform sales analysis](platform_sales.png)
![regional sales analysis](regional_sales_analysis.png)
![player engagement and gaming insights](player_engagement_and_gaming_insights.png)

## Key insights

- **Totals:** $799.07K revenue from 10K transactions, 5K customers, and a 4.32 average rating.
- **Platform:** PS5 leads with 47% of revenue, followed by Xbox Series X|S (34%) and PC (18.5%).
- **Edition:** Standard makes up 61% of revenue; Deluxe and Ultimate together make up about 39%.
- **Region:** North America is the top region and Los Angeles the top city. Prices are about the same everywhere, so differences come from volume.
- **Players:** Online and Story modes take about 58% of the 121K play hours. The 18–34 age group accounts for roughly two-thirds of them.
- **Trend:** Revenue peaks in March, May and August, then falls about 15% by October.

## Tools and techniques

- Power BI Desktop: page navigation, slicers, bookmarks, custom theme
- DAX measures: Total Revenue, Total Transactions, Total Units Sold, Total Customers, Average Rating, Average Selling Price, Total Play Hours, Average Mission Completion and more
- Visuals: KPI cards, donut, bar, column, area and line charts, decomposition tree, maps


## Files

- `GTA_VI_Dashboard.pbix`: the Power BI report
- `images/`: dashboard screenshots
- Data source: AI-generated synthetic dataset


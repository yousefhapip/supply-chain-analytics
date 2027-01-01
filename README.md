# Supply Chain Performance Dashboard

An interactive Power BI report exploring supply chain revenue, profitability, customer segments and delivery performance. The updated report uses DAX measures to generate HTML content for custom visuals.

## Report pages

- **Executive Overview** — Revenue, profit, orders and market performance.
- **Product & Customer Performance** — Product categories, customer segments and sales breakdowns.
- **Delivery & Operations** — Late orders and shipping performance by mode and market.

## Tools

- Power BI Desktop
- DAX and HTML Content custom visual
- Power Query
- Dimensional data modeling and interactive slicers

## Project files

- [SupplyChain.pbix](PowerBI/SupplyChain.pbix) — Power BI report.
- [Insights and Recommendations](INSIGHTS.md) — Findings and interpretation.

Open the PBIX in Power BI Desktop. The report uses the HTML Content custom visual. Use the report slicers to explore the metrics. To refresh the data, update the Power Query source path to your local copy of the DataCo CSV.

## Dataset

DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS, by Fabian Constante, Fernando Silva and António Pereira (2019). [Mendeley Data](https://doi.org/10.17632/8gx2fvg2k6.1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The source contains 180,519 order lines and 65,752 distinct orders. Order counts use distinct order IDs. The late rate includes all orders in the current filter context, including cancelled orders.

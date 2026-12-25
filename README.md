# Supply Chain Performance Dashboard | Power BI

A three-page Power BI report exploring revenue, profitability, product and customer performance, and shipping outcomes using the DataCo supply chain dataset.

## Business questions

### Executive Overview

- What are net revenue, profit, margin, order volume, units sold and average order value?
- Which markets and categories generate the most net revenue?
- How does revenue vary by calendar month across the years in the data?
- What share of orders is flagged late, and how does this vary by market?

### Product & Customer Performance

- Which products and categories generate the most net revenue?
- How does net revenue vary by customer segment?
- How do units sold, orders and discounts vary across selected categories?
- Which market, category, segment and product combinations contribute to revenue?

### Delivery & Operations

- How many distinct orders are flagged late, and what share of orders do they represent?
- How do actual and scheduled shipping days compare by shipping mode?
- Which modes have the largest displayed shipping-days variance?

## Report previews

### Executive Overview

![Executive Overview](Previews/Executive-Overview.png)

### Product & Customer Performance

![Product & Customer Performance](Previews/Product-Customer.png)

### Delivery & Operations

![Delivery & Operations](Previews/Delivery-Operations.png)

## Highlights

- Net revenue is approximately 33.05M and recorded profit is 3.97M, with a margin of about 12%. The source `Order Item Total` sums to 33,054,402.38.
- Europe leads the displayed markets at about 9.8M in net revenue, followed by LATAM at 9.2M.
- Consumer is the largest displayed customer segment at about 17.2M in net revenue.
- 36,048 distinct orders are flagged late, or 54.8% of all 65,752 distinct orders in the unfiltered view.
- Second Class has the largest displayed shipping-days variance at 1.99 days. Pacific Asia has the highest displayed market late rate at 55.3%.

See [Insights and Recommendations](INSIGHTS.md) for interpretation and proposed actions. A [LinkedIn draft](SupplyChain-LinkedIn-Post.md) is included.

## Workflow

1. Prepare the source data in Power Query.
2. Organize order lines in `FactOrderLines` with product, customer, destination, payment, shipping and date dimensions.
3. Create DAX measures for revenue, profitability and shipping performance.
4. Explore the report with the date, market, category, customer segment and shipping-mode slicers where available.

## Order and delivery definitions

The source is at order-line grain. The report counts distinct order IDs in the current filter context.

```dax
Orders = DISTINCTCOUNT(FactOrderLines[Order Id])

Late Orders =
CALCULATE([Orders], FactOrderLines[Late_delivery_risk] = 1)

Late Delivery % = DIVIDE([Late Orders], [Orders])
```

The late rate is the share of distinct orders with at least one visible line flagged `Late_delivery_risk = 1`. Its denominator is all distinct orders in the current context. In the source CSV, none of the 2,855 orders marked Shipping canceled are flagged late. They remain in the unfiltered denominator.

The source `Order Item Total` already reflects item discounts. Subtracting `Order Item Discount` again from this field would double count the discount. The report's displayed revenue matches the source total to the shown precision.

The executive trend groups by calendar month across years. Use the date slicer to narrow the period when comparing individual years.

## Source data

The DataCo CSV contains 180,519 order lines, 65,752 distinct order IDs and 118 distinct product IDs. Order dates span January 2015 through January 2018.

Fabian Constante, Fernando Silva and António Pereira (2019), [DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS, Mendeley Data](https://doi.org/10.17632/8gx2fvg2k6.1). Dataset published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Project files

- `PowerBI/SupplyChain.pbix` contains the Power BI report.
- `Previews/` contains the three report page images.
- `INSIGHTS.md` contains findings and recommendations.

Open the PBIX in Power BI Desktop. If you need to refresh it, review the Power Query source settings and point them to your local copy of the source data.

The local `.gitignore` excludes PBIX and CSV files by default. Check the files included in your repository before publishing the report.

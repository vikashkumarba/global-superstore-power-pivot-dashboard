# Global Superstore Sales Performance Dashboard

**Vikash Kumar · Microsoft Excel · Power Pivot · PivotTables · PivotCharts · Slicers**

[Download the Excel workbook](<Global Superstore1.xlsx>)

Which product categories turn sales into profit? This interactive Excel dashboard lets a sales manager compare categories, regions and customer segments, then inspect monthly sales for a selected combination.

## Dashboard Preview

![Global Superstore Sales Performance Dashboard](dashboard.jpg)

## Dashboard at a glance

The workbook opens with **Africa × Home Office × Furniture** selected. The four cards summarize 119 order lines. The table shows the underlying values before the dashboard rounds sales and profit to 39K and 4K.

| KPI | Saved selection | All 51,290 order lines | Calculation |
|---|---:|---:|---|
| Total sales | 38,532.03 | 12,642,501.91 | Sum of Sales |
| Total profit | 3,671.79 | 1,467,457.29 | Sum of Profit |
| Total quantity | 283 | 178,312 | Sum of Quantity |
| Total orders | 106 | 25,035 | Distinct Order IDs |

All four saved KPI values match an independent calculation from the order lines. An order can contain several products, so adding order counts across categories can double-count orders.

## Business findings

- **Technology leads in both sales and profit.** It generated 4.74 million in sales and 663,779 in profit across all markets.
- **Furniture warrants a margin review.** It outsold Office Supplies by about 324,000 but earned about 233,000 less profit. Compare discounts and shipping costs by sub-category before changing pricing.
- **Consumer accounts for 51.5% of sales.** Its 6.51 million in sales exceeds Corporate and Home Office combined.
- **September leads in the saved selection.** Sales reached 6,227.04, compared with 1,026.78 in April. The chart groups matching calendar months across years. Check individual years before planning seasonal inventory.

## Explore the dashboard

1. Open the workbook in desktop Excel with Data Model support and select **Dashboard**.
2. Use the clear-filter icon on each of the three slicers to see the full dataset.
3. Select a region, segment and category. Follow the KPI cards and monthly trend for that combination.
4. Use the comparison charts to see how alternatives perform under the other two filters.

| Dashboard view | Connected slicers | What the view compares |
|---|---|---|
| KPI cards and monthly sales | Region, Segment, Category | Selected totals and January–December sales |
| Sales by category | Region, Segment | Product categories within the selected customer group and region |
| Sales by segment | Region, Category | Customer groups within the selected region and category |
| Profit by region | Segment, Category | Regional profit for the selected segment and category |

**Why chart totals differ.** With the saved filters, Sales by Segment includes all three segments and totals 194,650.64. Home Office contributes 38,532.03, which matches the sales card. The saved regional chart shows four regions, so its subtotal should be read as the sum of those displayed regions.

## Workbook structure

| Worksheet | Contents |
|---|---|
| `Fact_Orders` | 51,290 order lines with sales, profit, quantity, customer, product and shipping fields |
| `Dim_Returns` | 1,172 return records with order ID and market |
| `Dim_People` | 13 person-to-region assignments |
| `KPI` | Four PivotTables feeding the dashboard cards |
| `Sales_by _Category`, `Profit_by_Region`, `Monthly_Sales_Trend`, `Sales_by_Segment` | Four supporting PivotTables for the charts |
| `Dashboard` | Four KPI cards, four charts and three slicers |

The workbook uses the Excel Data Model and eight PivotTables. The figures above use the order lines as recorded, with no additional deduction for returns. Profit margin, calculated as total profit divided by total sales, is 11.61% overall and 9.53% for the saved selection.

## Data and files

- [Global Superstore on Kaggle](https://www.kaggle.com/datasets/shekpaul/global-superstore) is the dataset reference supplied with the project. All figures here come from the included workbook.
- [Global Superstore1.xlsx](<Global Superstore1.xlsx>) contains the source sheets, analysis and interactive dashboard.
- `README.md` documents the calculations, findings and filter behavior.
- `dashboard.jpg` — screenshot of the interactive dashboard.

# 💰 Revenue & Profitability Dashboard (Power BI)

An interactive Power BI dashboard that shows revenue, cost of goods sold (COGS) and profit in one view, so a business can see where it makes money and where it does not.

> **Dataset:** sample financial data covering **700 sales records** across **5 customer segments**, **5 countries** and **6 products**, from September 2013 to December 2014, with units sold, prices, discounts, net sales, COGS and profit for each record.

---

## 📊 Dashboard Preview

![Revenue & Profitability Dashboard](images/dashboard-preview.png)

The dashboard is a single page, **COGS, Revenue & Profit Overview**. Four slicers (Year, Product, Country and Segment) filter every visual, so stakeholders can explore performance without touching the data.

| Component | Type | What it shows |
|---|---|---|
| **KPI cards** | Cards | Total COGS, net sales, profit, profit margin % and units sold |
| **Monthly Trend** | Line chart | COGS, net sales and profit by month |
| **Product: COGS vs Net Sales** | Clustered bar chart | Cost against revenue for each of the 6 products |
| **Product: Profit** | Bar chart | Profit earned by each product |
| **Segment: Net Sales vs Profit** | Clustered column chart | Revenue against profit for each customer segment |
| **Country Summary** | Matrix | Units, COGS, net sales, profit and profit margin % for each country |
| **Year / Product / Country / Segment** | Slicers | Filter the whole page |

---

## 💼 Business Value

Knowing total revenue is not the same as knowing what is profitable. Revenue, cost and profit are often reported separately, which makes it hard to see which segments, products or markets are growing the business and which are quietly losing money. This dashboard puts all three side by side, with the profit margin calculated one consistent way.

**What the dashboard delivers**

- **Revenue, cost and profit together.** Every chart compares what was earned with what it cost, not revenue alone.
- **Profit margin as a standard KPI.** One measure is reused across the cards, charts and table, so every view uses the same definition.
- **Self-service exploration.** Managers can slice by year, product, country or segment in a click, instead of requesting a new report.
- **Easy to repoint.** The report loads one Excel table, so it can be pointed at a company's own financial data.

**Decisions it can support**

| Business question | Dashboard view | Example decision |
|---|---|---|
| Is the business profitable overall? | KPI cards | Track headline margin against targets |
| Which customer segments make money? | Segment: Net Sales vs Profit | Re-price or restructure loss-making segments |
| Which products earn the most profit? | Product: Profit + COGS vs Net Sales | Prioritise stock, marketing and investment |
| Which markets are most profitable? | Country Summary matrix | Focus on high-margin markets and fix weak ones |
| When does revenue peak? | Monthly Trend + Year slicer | Plan inventory, staffing and cash flow around peaks |

### Sample insights from the data

Amounts are shown as recorded in the source data. These figures can be reproduced with the dashboard's cards, charts and slicers unless marked †.

| Area | Finding |
|---|---|
| **Overall** | **118.7M** in net sales, **101.8M** in COGS and **16.9M** in profit, a **14.2%** profit margin, on 1.13M units sold |
| **Segment** | **Government** earns 44.2% of sales but **67.4% of profit** (21.7% margin). Government and Small Business together bring in 80.0% of sales and 91.9% of profit |
| **Loss-making segment** | **Enterprise** generates 19.6M in net sales (16.5% of the total) but costs 20.2M to deliver, a **loss of 0.61M (-3.1% margin)**. Every product is unprofitable in this segment |
| **High-margin niche** | **Channel Partners** earn a **73.1% margin**, but on only 1.5% of sales (1.8M) |
| **Product** | **Paseo** is the clear leader with 27.8% of sales and 28.4% of profit (4.8M). Product margins sit in a narrow band, from 12.6% (Velo) to 15.9% (Amarilla), so segment drives profit more than product does |
| **Country** | Sales are evenly spread, from 17.6% to 21.1% per country. The **United States has the highest sales (25.0M) but the lowest margin (12.0%)**, while France (15.5%) and Germany (15.7%) earn more profit from less revenue |
| **Peak months** | **October 2014 (12.4M) and December 2014 (12.0M)** are the two strongest months and make up 26.4% of 2014 net sales. December 2014 also has the highest profit (2.0M) |
| **Discounts †** | Sales made at a **high discount band** carry a **9.1% margin**, against 21.9% with no discount (Low 17.9%, Medium 14.4%) |

> † Calculated from the underlying data. The dashboard has no Discount Band visual or slicer. See [Potential Enhancements](#-potential-enhancements).

> **Note:** 2013 contains only September to December (4 months), so comparing 2013 with 2014 total sales is not like-for-like. The monthly chart adds each month across all years, so with no Year selected, September to December include both years. Use the Year slicer to view a single year.

---

## 🧱 Data Model & Workflow

1. **Import & prepare** the `financials` table from Excel with Power Query: set data types, make Units Sold a whole number, round Discounts and Sales to one decimal place, rename `Month Name` to `Month` and convert Segment names to uppercase.
2. **Check integrity.** The table has no missing values or duplicate rows, and net sales minus COGS equals profit on every record.
3. **Add a date table** with `CALENDARAUTO`, providing Year, Month and Month Number for the Year slicer and the monthly trend.
4. **Define the KPIs once** as four DAX measures that every visual reuses.
5. **Visualise** the measures on a single report page and add interactivity with four slicers.

### Model guide

| Table | Purpose |
|---|---|
| `financials` | Fact table: segment, country, product, discount band, units, prices, gross sales, discounts, net sales, COGS, profit and date fields |
| `Date` | Calendar table with Year, Month and Month Number |

---

## 🧮 DAX Highlights

Measures are shown as used in the report.

**Core measures**: net sales (after discounts), COGS and profit.

```dax
Total Net Sales = SUM( 'financials'[ Sales] )
Total COGS      = SUM( financials[COGS] )
Total Profit    = SUM( financials[Profit] )
```

**Profit margin**: `DIVIDE` returns a blank instead of an error when a filter leaves no sales, so the matrix and cards stay clean.

```dax
Profit Margin % = DIVIDE( [Total Profit], [Total Net Sales] )
```

**Date table**: built from the data, so the calendar always matches the period covered.

```dax
Date =
ADDCOLUMNS(
    CALENDARAUTO(),
    "Year", YEAR( [Date] ),
    "Month", FORMAT( [Date], "mmm" ),
    "MonthNum", MONTH( [Date] )
)
```

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **Data preparation** | Power Query data typing, rounding, renaming and text transformation |
| **Data modelling** | Fact table, calendar table, reusable measures |
| **DAX** | `SUM`, `DIVIDE`, `CALENDARAUTO`, `ADDCOLUMNS`, `FORMAT`, `YEAR`, `MONTH` |
| **Analysis** | Profitability analysis by segment, product and country, cost-vs-revenue comparison, seasonality |
| **Dashboard design** | KPI cards, line, bar, column and matrix visuals, slicers, layout and formatting |
| **Business communication** | Turning financial data into margins and decision-ready views |

---

## 🚀 Getting Started

**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

1. Download **`Financial Performance Dashboard.pbix`** and **`Financial Sample.xlsx`** from this repository.
2. Open the `.pbix` file in Power BI Desktop. The saved data source path points to the author's machine, so re-point it: **Home → Transform data → Data source settings → Change Source…**, then select `Financial Sample.xlsx`.
3. Click **Close & Apply** to refresh the model.
4. Use the Year, Product, Country and Segment slicers to explore the data.

---

## 📁 Repository Structure

```text
revenue-profitability-dashboard-powerbi/
├──revenue-profitability-dashboard.pbix    # Final report: data model, DAX, visuals
├── raw-data.xlsx                          # Source data (financials table)
├── images/
│   └── dashboard-preview.png              # Dashboard screenshot used in this README
└── README.md
```

---

## 🔭 Potential Enhancements

- **Add Discount Band to the dashboard** as a slicer or chart, since margin falls sharply as discounts rise.
- **Add a profit margin % view by segment and product** so loss-making combinations are visible at a glance.
- **Add year-over-year and month-over-month measures**, once a full comparison period is available.
- Add **Gross Sales and Discounts** to show how much revenue is given away in discounts.
- Connect the report to a **live data source** with scheduled refresh in Power BI Service.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

*This project uses sample data for portfolio and learning purposes.*

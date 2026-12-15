# DAX measures and KPI logic

**Josiah Ajah-Okike | Power BI capstone | MGMT-6219**

The following formulas document the calculation logic used in the dashboard. Measure names and visual field assignments were checked against the saved PBIX report definition; expressions are reconstructed examples based on Appendix D of the final report, not verbatim exports from the embedded model. Source column names follow the Shopify exports and saved visual fields where available; confirm names before reuse. Each measure is created separately in Power BI. No source records are included.

## 1. Sales Overview

```dax
Total Sales 2026 = SUM('Sales'[Total sales])
Total Sales 2025 = SUM('Sales'[Total sales (previous_year)])
Total Orders 2026 = SUM('Sales'[Orders])
Total Orders 2025 = SUM('Sales'[Orders (previous_year)])
AOV 2026 = DIVIDE([Total Sales 2026], [Total Orders 2026])
AOV 2025 = DIVIDE([Total Sales 2025], [Total Orders 2025])
```

Total sales uses reported Shopify total sales, including taxes and applicable charges. AOV is total sales per order, not a mean of monthly AOV values. Prior-year columns represent the corresponding 2025 months.

```dax
Sales YoY Growth =
DIVIDE([Total Sales 2026] - [Total Sales 2025], [Total Sales 2025])

Orders YoY Growth =
DIVIDE([Total Orders 2026] - [Total Orders 2025], [Total Orders 2025])

AOV YoY Growth =
DIVIDE([AOV 2026] - [AOV 2025], [AOV 2025])
```

Format growth measures as percentages; DIVIDE returns blank for a zero denominator by default. Month filters provide the comparison context. Conditional formatting distinguishes positive and negative growth.

## 2. Product and Market Performance

```dax
Canada Sales Share =
DIVIDE(
    CALCULATE(SUM('Markets'[Total sales]), 'Markets'[Billing country] = "Canada"),
    CALCULATE(SUM('Markets'[Total sales]), REMOVEFILTERS('Markets'[Billing country]))
)

Canada Sales Share 2025 =
DIVIDE(
    CALCULATE(SUM('Markets'[Total sales (previous_year)]), 'Markets'[Billing country] = "Canada"),
    CALCULATE(SUM('Markets'[Total sales (previous_year)]), REMOVEFILTERS('Markets'[Billing country]))
)
```

The denominator covers all billing countries. Format as percentages. Country comparisons use the Markets table; product rankings use the Products table. The saved visuals aggregate product sales and net items sold directly. Equivalent reusable measures are:

```dax
Product Sales = SUM('Products'[Total sales])
Net Quantity Sold = SUM('Products'[Net items sold])
```

Rank products by sales and categories by net quantity using visual-level Top N filters. Product totals are not interchangeable with monthly sales totals.

## 3. Website and Conversion Performance

```dax
Completed Checkouts 2026 =
SUM('Website'[Sessions that completed checkout])

Total Sessions 2026 = SUM('Website'[Sessions])

Conversion Rate 2026 =
DIVIDE([Completed Checkouts 2026], [Total Sessions 2026])

Conversion Rate 2025 =
DIVIDE(
    SUM('Website'[Sessions that completed checkout (previous_year)]),
    SUM('Website'[Sessions (previous_year)])
)
```

The headline conversion rate is weighted by sessions, not an average of monthly percentages. Format as a percentage with sufficient decimal places. The saved monthly conversion chart uses the reported monthly conversion-rate columns; the ratio measures above describe the KPI logic and a reusable alternative for aggregated periods.

## 4. Shopping journey

The saved journey table uses `Conversion Funnel[Stage]`, `Conversion Funnel[Funnel Value]` and `Conversion Funnel[Stage Retention]`. The original table expressions were not extracted. The documented calculation logic is:

| Stage | Session count | Stage retention |
|---|---|---|
| Total sessions | Sum of sessions | 100% |
| Cart additions | Sum of sessions with cart additions | Cart additions / total sessions |
| Reached checkout | Sum of sessions that reached checkout | Reached checkout / cart additions |
| Completed checkout | Sum of sessions that completed checkout | Completed checkout / reached checkout |

Stage retention differs from the headline website conversion rate, whose denominator is all sessions. The table does not track individual customers across visits. Unusual traffic should be investigated before interpreting conversion changes.

## 5. Verification and scope

The six KPI definitions were checked against the final report and the supplied dashboard captures. The saved report configuration confirms the referenced primary measure names and visual fields. The reconstructed expressions have not been executed in the original Power BI model. Original datasets and the PBIX are excluded from this portfolio.

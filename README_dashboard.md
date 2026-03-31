# Excel Dashboard 1 (Excel+Report+1+Data.xlsx) — README

## Objective
This Excel dashboard is designed to provide a **high-level financial performance view** of a business by summarizing transaction-level data into actionable insights.

It helps stakeholders quickly answer
- How much **Revenue, Expenses, and Profit** are being generated
- Which **Payment Methods** and **Product Lines** contribute most to results
- Where performance varies by **Region**, **Department**, and **Customer Segment**
- How performance changes over time (via the underlying transaction dates)

## Dataset used
The dashboard is powered by the `Data` sheet which contains **2000 transactions** spanning **2022-01-01 to 2023-12-31**.

Key columns
- `Transaction_ID` unique transaction identifier
- `Transaction_Date` transaction date
- `Revenue`, `Expenses`, `Profit` monetary measures
- `Category`, `Region`, `Department`, `Product_Line`, `Customer_Segment` dimensions for slicing
- `Payment_Method` (Cash, Credit Card, Bank Transfer, PayPal)
- `Discount` discount rate applied

## Dashboard outputs (what the pivots summarize)
The workbook includes several pivot tables that serve as the dashboard’s backbone

### Pivot 1 — Profit by Payment Method
Shows **Sum of Profit** split by payment method.

### Pivot 2 — Revenue by Product Line
Shows **Sum of Revenue** split across product lines (e.g., Healthcare, Electronics, Clothing, Software, Furniture).

### Pivot 3 — Revenue/Expenses/Profit by Department
Shows **Sum of Revenue**, **Sum of Expenses**, and **Sum of Profit** by department.

### Pivot 4 — Transaction count by Region
Shows the **Count of Transaction_ID** per region.

### Pivot 5 — Average Expenses by Category
Shows **Average of Expenses** by category.

## Snapshot KPIs from the data
- Transactions: 2000
- Date range: 2022-01-01 to 2023-12-31
- Total Revenue: 53,965,575
- Total Expenses: 33,472,046
- Total Profit: 20,493,529
- Profit margin: 38.0%
- Average discount: 14.5%

## How to use the dashboard (intended workflow)
Filter by dimensions like **Region / Department / Product Line / Customer Segment / Payment Method** and watch the pivots (and any linked charts) update.

Common questions this dashboard supports
- Which product line should we prioritize for growth
- Which regions are underperforming (low or negative profit)
- Which departments drive profitability
- What payment methods correlate with higher profit contribution

## Notes / Assumptions
- `Profit` is treated as already computed in the dataset (Revenue - Expenses).
- `Discount` is treated as a proportion (0 to 1).


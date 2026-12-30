# DMart Sales Analysis Dashboard | Microsoft Excel

An interactive retail sales analysis project built in Microsoft Excel. The workbook organizes order-level data, summarizes performance using Pivot Tables, and presents key metrics and trends in a dashboard.

## Project Overview

This project explores DMart sales data for 2023 and 2024. It is designed to make retail sales, profit, discounts, order volume, product-category performance, regional performance, payment preferences, monthly sales trends, and city-level profit comparisons easier to review.

The workbook contains three sheets:

- **Raw Data** — order-level source data imported into the workbook.
- **Pivot tables** — summarized measures and category-wise, region-wise, payment-mode, monthly, and city-level analysis.
- **Dashboard** — KPI cards, charts, and interactive slicers for region and year.

## Project Objectives

- Organize and work with retail order data in Excel.
- Summarize sales, profit, discounts, quantities, and order counts.
- Compare sales across product categories, regions, and payment modes.
- Review monthly sales trends.
- Identify the top three cities by profit in the prepared summary.
- Present the analysis in an interactive, easy-to-read dashboard.

## Dataset Description

The workbook's **Raw Data** sheet contains **15,345 data records** and **14 columns**. The records cover order dates in **2023 and 2024**.

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `region` | Sales region |
| `category` | Product category |
| `sales` | Sales amount before the discount calculation |
| `discount` | Discount rate |
| `discount_amt` | Discount amount |
| `total_amt` | Total amount after discount |
| `quantity` | Quantity in the order |
| `order_date` | Date the order was placed |
| `delivery_date` | Delivery date |
| `customer_type` | Customer classification |
| `payment_mode` | Payment method |
| `profit` | Profit amount |
| `city` | City associated with the order |

The workbook includes four regions (East, North, South, West), five product categories (Clothing, Electronics, Grocery, Home Care, Personal Care), three payment modes (Card, Cash, UPI), and customer types (Member, Regular, New).

> The dataset is embedded in the workbook's Raw Data sheet. A separate original dataset file was not included with the reviewed upload. Add it to the repository if you want to distribute it separately.

## Tools and Techniques

**Tool**
- Microsoft Excel

**Techniques and features visible in the workbook**
- Raw data organization
- Pivot Tables and aggregation
- Sum, average, and count summaries
- KPI cards
- Column charts
- Doughnut chart
- Line chart
- Interactive slicers for region and order year
- Dashboard layout and data visualization

## Key Features

- Summary KPIs for total sales, total profit, average discount, units sold, and total orders.
- Sales breakdown by product category.
- Sales comparison by region.
- Sales comparison by payment mode.
- Monthly sales trend.
- Top three cities by profit.
- Region and year slicers to filter the dashboard.

## Dashboard Highlights

The following figures are shown in the workbook's Pivot Tables and dashboard. Amounts are displayed in the workbook's units; no currency symbol is specified in the workbook.

| Metric | Workbook value |
|---|---:|
| Total sales | 29,388,622.50 (29.39M) |
| Total profit | 6,872,139.81 (6.87M) |
| Average discount | 25.04% |
| Units sold | 76,831 |
| Total orders | 15,345 |

Additional observations from the prepared summaries:

- **Category sales:** Electronics is the highest category at approximately 5.98M.
- **Regional sales:** North is the highest region at approximately 7.61M.
- **Payment mode:** Card has the highest sales at approximately 9.83M.
- **Top three cities by profit:** Chennai (approximately 1.16M), Delhi (approximately 1.16M), and Mumbai (approximately 1.16M). Chennai ranks first among the three shown.
- **Monthly sales:** January is highest in the monthly summary at approximately 2.60M.

These are descriptive observations from the workbook summaries, not causal explanations or forecasts.

## Workbook Structure

```text
DMart-Sales-Analysis/
├── README.md
└── Dmart_dashboard.xlsx
```

If you add the original dataset as a separate file, update the structure above and document its filename and format.

## How to Use the Project

1. Download or clone this repository.
2. Open `Dmart_dashboard.xlsx` in Microsoft Excel.
3. Select the **Dashboard** sheet to view the KPIs and charts.
4. Use the **region** slicer to filter the dashboard by East, North, South, or West.
5. Use the **Years (order_date)** slicer to filter by 2023 or 2024.
6. Review the **Pivot tables** sheet to see the supporting summaries.
7. Review the **Raw Data** sheet to inspect the underlying order-level records.

For the interactive slicers and workbook features, use the desktop version of Microsoft Excel. If you change the source data, refresh the Pivot Tables and confirm that the dashboard summaries update correctly.

## Portfolio Note

This project demonstrates practical use of Microsoft Excel for data preparation, aggregation, analysis, and dashboard reporting. It can support discussion of how a retail business might monitor sales performance across products, regions, payment methods, months, and cities.

## Author

**[Your Name]**  
Aspiring Data Analyst | Engineering Student

- GitHub: [Add your GitHub profile URL]
- LinkedIn: [Add your LinkedIn profile URL]

# Amazon Business Analytics Dashboard (Excel)

A three-page Excel dashboard on four years of Amazon-style order data: business overview, product profitability, and shipping and regions.

## The question it answers
Where does the business actually make its money, which products lose it, and how do region and shipping choice change the picture?

## What it shows
Three pages, each driven by a Year slicer so every chart can be filtered to 2015, 2016, 2017 or 2018.

### 1. Business Overview
![Business Overview](screenshots/01-business-overview.png)
*Business Overview: the headline numbers, sales by segment and category, and the four-year sales trend.*

- KPI cards: 5,009 total orders, $2,297,200.86 total sales, $286,397.02 total profit, 12.47% profit margin.
- Sales by segment and sales by category.
- Monthly sales trend across the full four years.

### 2. Products and Profit Analysis
![Products and Profit Analysis](screenshots/02-products-and-profit.png)
*Products and Profit Analysis: profit and loss by sub-category, and the top 10 products by profit.*

- KPI cards: product sales, product profit, 37,873 units sold, 15.62% average discount.
- Profit by sub-category, and a separate chart of the sub-categories that lose money.
- Top 10 products by profit.

### 3. Shipping and Regions Analysis
![Shipping and Regions Analysis](screenshots/03-shipping-and-regions.png)
*Shipping and Regions Analysis: ship mode, shipping days, and sales and profit by region.*

- KPI cards: 3.96 average shipping days, 264 same-day shipments, top ship mode share, top region sales.
- Orders by ship mode and average shipping days per mode.
- Sales and profit by region, and the top 5 states by profit.

## Key findings
- **West is the strongest region** on both measures: $725,457.82 in sales and $108,418.45 in profit, the highest of the four regions.
- **59.8% of orders ship Standard Class** (2,994 of 5,009), and those orders take 5.01 days on average, against 0.04 days for Same Day.
- **Tables is the biggest loss in the business**: -$17,725.48 on $206,965.53 of sales across 319 order lines. The average discount on Tables is 26.1%, well above the 15.62% across all orders, which is where the loss comes from.
- Bookcases (-$3,472.56) and Supplies (-$1,189.10) are the only other sub-categories in the red. Every other sub-category is profitable.
- The business overall: $2,297,200.86 in sales, $286,397.02 in profit, a 12.47% margin.

## Recommendation
Tables is the one place where a pricing decision would change the result: it loses $17,725 on $206,966 of sales, and the average discount on it is 26.1% against 15.62% across the business. Bringing the Tables discount back toward the company average is the first thing to test, because the loss is concentrated in one sub-category and nothing else in the mix comes close. Bookcases (-$3,473) and Supplies (-$1,189) are the only other lines in the red, so they are the second look, not the first.

## Tools
Microsoft Excel: Power Query for the data import, PivotTables and PivotCharts for every visual, a Year slicer on each page, and a custom dashboard layout.

## Files
- \`excel/amazon-sales-dashboard.xlsx\`: the workbook, with the three dashboard pages, the pivot tables behind them on \`pivot tablem\`, the Power Query output on \`Sheet1\`, and the raw table on \`Dataset\`.
- \`data/amazon-sales-clean.csv\`: the \`Dataset\` sheet exported as CSV, 9,994 rows, dates as ISO and text trimmed.
- \`screenshots/\`: the three dashboard pages as images.

## How to open it
Download the \`.xlsx\` and open it in Excel 2016 or later. If Excel opens it in Protected View, click **Enable Editing**. Use the Year slicer at the top of each page to filter, and switch pages with the buttons on the left.

## Dataset
\`Dataset\` sheet: 9,994 order lines covering 5,009 orders from January 2015 to December 2018, with order and ship dates, ship mode, customer and segment, city, state and region, product, category and sub-category, sales, quantity, discount, profit and a precomputed \`shipping days\` column.

Source: project dataset used for this analysis. _Add the original source (course, Kaggle or internship) if there was one._

Data quality: no duplicate rows, 11 rows missing \`Postal Code\` and nothing else missing, and \`shipping days\` is calculated as Ship Date minus Order Date.

---

**Malak Mohammed Salah** · Junior Data Analyst · BIS graduate, Modern Academy (GPA 3.85, High Distinction)
[LinkedIn](https://www.linkedin.com/in/malak-mohammed-salah-0956192b1) · [GitHub](https://github.com/malak-mo) · malakmsalah23@gmail.com

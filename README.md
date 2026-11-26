# Seven Sages Brewing Company: Sales Data Model and Report in Power BI

**Business question:** Where does a craft brewery make its money, and where is margin slipping, across customers, products and months of fiscal year 2021?

## Key findings

- FY2021 (October 2020 to September 2021) sales were $167.57K USD, or $224.21K CAD at the daily exchange rate, at a 14.7% gross profit margin.
- Distributors were 56% of sales ($94.44K) at the lowest margin (12.9%). Their quarterly sales fell from $25.54K in Q1 to $18.00K in Q4.
- Total sales fell 28% from Q1 ($46.58K) to Q4 ($33.63K), and margin eased from 16.0% to 13.1%.
- Scholar's Saison is 13.6% of units but only 0.3% of gross profit.
- Full kegs are 34.8% of sales at a 9.3% margin, the lowest of any size.

## What I did

- Combined 12 monthly sales logs into one Sales fact table in Power Query.
- Cleaned customer and product sources and merged the product list with the CFO Metrics Tracker.
- Built a Date table in Power Query with fiscal year starting October 1 and fiscal quarters such as "Q1 - FY2021".
- Built a star schema: one fact table and four dimensions (Customer, Product, Exchange Rate, Date), each one-to-many into Sales.
- Wrote DAX measures: Sales USD, Cost of Sales USD, Gross Profit Margin %, Sales CAD, PCT Unit Sales by Product, PCT Gross Profit by Product.
- Built four report pages, each with an executive summary: Sales and GPM, Gross Profit and Unit Sales, Product Type, and Seasonality.

## Tools

Power BI Desktop, Power Query (M), DAX.

## Files

| File | What it is |
|---|---|
| `Ayobami Olanrewaju - SSBC.pbix` | The data model and four-page report, with data loaded |
| `README.txt` | Original notes on the model and how to refresh the data |
| `Source Files/` | The source files the model reads: CFO Metrics Tracker, customer list, USD-CAD exchange rates, product offerings PDF, and 12 monthly sales logs. Provided by Udacity |
| `NOTICE.md` | Terms of use |

## How to view

Open the `.pbix` file in Power BI Desktop (free). The data is already loaded. To refresh on your computer, set the `SourceFolder` parameter to the full path of the `Source Files` folder (see `README.txt`).

## About this project

Completed for the Udacity Data Analysis and Visualization with Microsoft Power BI Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.

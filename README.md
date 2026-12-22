# E-Commerce Sales & Profitability Dashboard (Power BI)

An end-to-end, 4-page **Power BI Project (`.pbip`)** analyzing Indian E-Commerce sales, profitability, regional performance, payment mix, and customer retention across **500 orders** and **1,500 line items** (FY 2018).

![E-Commerce Sales & Profitability Power BI Dashboard](assets/dashboard_preview.png)

## Executive Snapshot (FY 2018)

| KPI | Value | Key Insight |
| :--- | :---: | :--- |
| **Total Sales** | **₹4,37,771** | Peak months: Jan (₹61.6K), Mar (₹60.7K), Nov (₹48.5K) |
| **Net Profit** | **₹36,963** | **8.44%** overall profit margin |
| **Total Orders / Units** | **500 / 5,615** | **₹875.54** Average Order Value · 336 unique customers |
| **Top Category** | **Electronics** | ₹1,66,267 sales (38.0% share); Clothing leads profit (₹13,325) |
| **Top Payment Mode** | **COD** | ₹1,55,181 sales (35.4%); Credit Card yields highest margin |
| **Top States** | **Maharashtra & MP** | ₹1,02,498 & ₹87,463 combined 43.4% of national revenue |
| **Loss Drivers** | **Electronic Games & Rajasthan** | -₹644 sub-category loss · -₹323 state loss · 4 loss months (May, Jul, Sep, Dec) |

## Architecture & Data Model

Built on a normalized **Star Schema** with zero nulls and zero unmatched foreign keys:

- **Fact Table:** `Details` (1,500 line items — Amount, Profit, Quantity, Category, Sub-Category, PaymentMode)
- **Dimension Tables:** `Orders` (500 orders — `DD-MM-YYYY` parsed with `en-GB` culture, CustomerName, State, City) and calculated `DimDate` (`2018-01-01` to `2018-12-31`)
- **Relationships:** `Details[Order ID] *:1 Orders[Order ID]` and `Orders[Order Date] *:1 DimDate[Date]`
- **DAX Layer (`_Measures`):** 22 measures organized into 4 display folders:
  - `01. Sales & Revenue` — Total Sales, Total Profit, Profit Margin %, Total Orders, Total Quantity, AOV, Avg Units per Order, Sales Share %
  - `02. Time Intelligence` — Sales PM, Sales MoM %, Cumulative Sales YTD
  - `03. Profitability & Risk` — Profitable Line Items, Loss-Making Line Items, Loss Rate %, Total Loss Amount, Net Profit per Order
  - `04. Customers & Geo` — Unique Customers, Repeat Customers, Repeat Customer %, Sales per Customer, Active States, Active Cities

## Report Pages (`1280×720`)

1. **Executive Overview** — Dark navigation sidebar (`pageNavigator`), global dropdown slicers (`Quarter`, `Category`, `PaymentMode`, `State`), 6 KPI cards, Monthly Sales/Profit + Margin % combo chart, Payment Mode donut, Category breakdown, and Top 10 States bar chart.
2. **Product & Profit** — Loss-tracking KPI strip, Top 12 Sub-Categories (Sales vs Profit), Sub-Category Margin vs Sales bubble quadrant (sized by Quantity), and Sub-Category P&L table.
3. **Geo & Payments** — Geographic KPIs, **State × Category Sales Matrix**, Payment Mode Revenue & Margin % combo chart, and State & City Leaderboard.
4. **Customer Intel** — Customer retention KPIs (`Unique`, `Repeat`, `Repeat %`, `Sales/Customer`), Top 12 Customers by Revenue, Monthly Order Volume & AOV trend, and Customer Revenue Detail table.

## Repository Structure

```text
├── assets/
│   └── dashboard_preview.png                      # High-res 2400x1350 executive dashboard preview
├── PowerBI_Project/
│   ├── Ecommerce_Sales_Dashboard.pbip             # Power BI Project entry point
│   ├── Ecommerce_Sales_Dashboard.Report/          # Report pages, visuals, custom theme & SVG canvas
│   └── Ecommerce_Sales_Dashboard.SemanticModel/   # Star Schema model & 22 DAX measures
├── Orders.csv                                     # Order headers (500 rows)
├── Details.csv                                    # Order line items (1,500 rows)
└── README.md
```

## How to Open Locally

1. Clone this repository and open `PowerBI_Project/Ecommerce_Sales_Dashboard.pbip` in **Power BI Desktop**.
2. Update the CSV paths under **Transform data → Data source settings** to point to your local `Orders.csv` and `Details.csv`.
3. Click **Refresh** to load all 1,500 line items.

---

**Author:** Ravi Kumar Singh — Data Analyst & BI Developer  
**Portfolio:** [mrravi07.vercel.app](https://mrravi07.vercel.app/) | **GitHub:** [@mrravi07](https://github.com/mrravi07)

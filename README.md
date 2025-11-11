🏬 SuperStore Sales & Forecasting Dashboard | Power BI Project

Retail data isn’t just about revenue—it’s about rhythm. Every order, shipment, and customer decision reveals how a business breathes.
I built this SuperStore Sales & Forecasting Dashboard to translate that rhythm into intelligence: understanding what drove historical performance and predicting where sales are heading next.

🎯 Business Objective

The project began with a fundamental retail question:

“How can a store chain convert its daily transaction data into a system that both explains past sales and anticipates future demand?”

The goal was to create a single interactive dashboard that:

Tracks multi-year sales and profit trends by category, state, and segment.

Provides granular Year-over-Year (YoY) and Month-over-Month comparisons.

Forecasts the next 15 days of sales using built-in Power BI time-series modeling.

Enables regional managers to identify profitable markets and optimize inventory.

The final solution acts as a self-service analytics environment—a dashboard that management can use without running SQL queries or Excel macros.

🧩 Data Model & Preparation
Source File	Role in Model
SuperStore_Sales_Dataset.csv / .xlsx	Raw transactional dataset (order ID, category, sub-category, region, state, quantity, sales, profit, shipping mode).
Super.Store.Sales.Dashboard2.pbix	Main Power BI file containing data model, DAX logic, and visual design.
Super Store Dashboard.png	Main KPI overview.
Sales Forecast.png	Forecast visualization page.
🔧 Data Transformation in Power Query

Cleaned categorical fields (removed nulls, trimmed spaces, corrected inconsistent region/state naming).

Created calculated columns for Year, Month, and Order Quarter.

Standardized data types for numeric fields (Sales, Profit, Quantity) to support time-series calculations.

Added a calendar table for continuous date ranges and better forecasting alignment.

Merged region and category lookups for faster DAX evaluation.

⚙️ Tech Stack

Power BI Desktop – modeling, DAX, forecasting visuals

Power Query (M) – ETL transformations

DAX – measures for YoY, profit ratio, AOV, and rolling averages

Excel/CSV – original dataset

Power BI Forecasting Model – exponential smoothing for 15-day projection

📊 Analytical Highlights
KPI	Metric	Description
Total Sales	1.6 M USD	Overall revenue generated across 3 years.
Total Quantity	22 K units	Number of items sold.
Total Profit	175 K USD	Net profit after discounts & shipping.
Average Order Value	≈ 75 USD	Sales ÷ Transactions.

Major Insights

🟢 California, New York, and Texas contribute ~40 % of revenue.

🔵 Office Supplies lead in sales volume; Technology offers highest margin per order.

🟣 Standard Class shipping covers > 70 % of deliveries—cost-efficient but slower.

🔸 Corporate segment delivers steady profit growth YoY; Home Office segment shows highest volatility.

🟠 Forecast module projects a positive trend (~12 % growth) for the next two weeks based on historical seasonality.

🧮 DAX & Model Logic
Objective	Core Measure
Year-over-Year Sales	CALCULATE(SUM(Sales), SAMEPERIODLASTYEAR(Calendar[Date]))
Year-over-Year Profit	CALCULATE(SUM(Profit), SAMEPERIODLASTYEAR(Calendar[Date]))
Profit Ratio %	DIVIDE(SUM(Profit), SUM(Sales))
Average Order Value	DIVIDE(SUM(Sales), COUNTROWS(Orders))
Rolling 3-Month Avg	AVERAGEX(DATESINPERIOD(Calendar[Date], MAX(Calendar[Date]), -3, MONTH), [Total Sales])
🔮 Sales Forecast Model (Embedded within Power BI)

The 15-day forecast leverages Power BI’s built-in Exponential Smoothing algorithm.
I configured it with:

Confidence Interval: 95 %

Seasonality Detection: Auto (≈ 30-day cycle)

Algorithm: ETS (A,A,N) — additive trend & seasonality

Training Data: Two years of daily sales

The forecast output is visualized with confidence bands, allowing business users to gauge potential revenue ranges instead of static numbers.

🖥️ Dashboard Views
🔹 Main Performance Dashboard

Features:

KPI cards for Sales, Quantity, Profit, Average Rating

Sales by Category and Sub-Category bars

Regional filter buttons (Central | East | South | West)

YoY Sales and Profit Trend lines

Segment and Payment Mode breakdown pies

🔹 Forecasting View

Highlights:

Dual visuals for historic vs forecasted sales

State-wise ranking panel with dynamic color scales

Interactive time slider to focus on recent months

Clear annotation of expected sales peaks and troughs

🧠 What I Learned

Integrating predictive analytics directly inside Power BI—no external Python scripts required.

Structuring a semantic model that remains performant even with > 20 K rows and dozens of measures.

Balancing aesthetic design (dark theme, accent colors) with information clarity.

Designing for different stakeholders: executives get KPIs at a glance; analysts get drill-through depth.

Translating technical outputs into business language—turning charts into conversations.

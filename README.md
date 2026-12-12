# Data Analytics Internship Portfolio (Datheon)

**Author:** Aliu Godwin Emmanuel

This repository holds four projects covering exploratory analysis, business intelligence, customer churn and financial performance.

| Task | Project | Tools |
|---|---|---|
| 2 | Executive Sales & Profit Dashboard | Power BI, Power Query, DAX |
| 3 | Customer Cohort & Churn Analytics | Power BI |
| 4 | Corporate Financial & Margin Dashboard | Power BI, DAX |

---

## Task 2: Interactive Executive Sales & Profit Dashboard

**Objective:** Turn raw sales records into an interactive dashboard for executives.

**Files**
- `superstore_sales(2).pbix`: Power BI dashboard
- `superstore_sales_report(2).pdf`: exported report

**What I did**
- Modelled the data as a star schema (orders fact table with customer, product and date dimensions).
- Wrote DAX measures for Total Sales, Total Profit, Profit Margin % and YoY Sales Growth %.
- Built KPI cards, a monthly sales trend, a category/sub-category treemap, and date and region slicers.

**Key insight:** [Which region or category drives or loses the most profit?]

---

## Task 3: Customer Cohort & Churn Analytics

**Objective:** Identify which customers leave and why, using the IBM Telco Churn dataset.

**Files**
- `telco_customer_churn(3).csv`: source data
- `telco_customer_churn(3).pbix`: churn dashboard
- `telco_churn_analytics_report(3).docx`: findings and recommendations

**What I did**
- Calculated the baseline churn rate (churned customers ÷ total customers).
- Grouped customers into tenure cohorts and contract types.
- Compared churn across payment methods, monthly charges and service types to find high-risk segments.

**Results**
- Overall churn rate: [ ]%
- Highest-risk segment: [ ]
- Top recommendation: [ ]

---

## Task 4: Corporate Financial & Margin Performance Dashboard

**Objective:** Track revenue, discounts, COGS and margins across business segments, using the Microsoft Financial Sample.

**Files**
- `financial_sample(4).xlsx`: source data
- `corporate finance dashboard(4).pbix`: financial dashboard
- `financial_margin_report(4).docx`: written analysis

**What I did**
- Structured the income flow: Gross Sales → Discounts → Net Sales → COGS → Profit.
- Created DAX measures for Gross Profit %, COGS Ratio and Segment Margin.
- Built a waterfall chart showing how discounts and costs reduce revenue.
- Added scenario sliders and actual-versus-budget variance analysis.

**Budget assumption:** [State how the budget targets were set]

**Key insight:** [Most and least profitable segment or product, with margin]

---

## How to Open
- `.ipynb`: Jupyter Notebook or VS Code
- `.pbix`: Power BI Desktop
- `.csv` / `.xlsx`: Excel

If Power BI cannot find a data source on refresh, update the file path under **Transform data → Data source settings**.

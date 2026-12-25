# PR. 2 Analyzer — Sales & Profitability Excel Dashboard

An end-to-end Excel data analysis and interactive dashboard project covering customer segmentation, What-If sensitivity modeling, statistical regression, and executive data storytelling.

---

##  Workbook Structure

| Sheet Name | Purpose & Key Features |
| :--- | :--- |
| **`Dashboard`** | Executive overview with KPI cards, monthly/category/regional summary tables, custom MoM growth arrows (`▲` / `▼`), Line/Bar/Pie charts, and key business insights. |
| **`Dataset`** | Clean transactional sales dataset (120 records) with dynamic `Gross Sales`, `Net Sales`, and `Profit` formulas plus a live `NOW()` timestamp column. |
| **`Customer_Analysis`** | Customer-level aggregation (`SUMIF`/`COUNTIF`), Conditional Formatting highlighting the **Top 10 Customers**, and a dynamic `LARGE` + `INDEX` + `MATCH` ranking table. |
| **`What_If_Analysis`** | 1-variable sensitivity table and Scenario Manager evaluating the impact of discount rate changes (0%–30%) on total profit and break-even thresholds. |
| **`Statistical_Analysis`** | Descriptive statistics (`Mean`, `Median`, `Std Dev`, `Skewness`, `Kurtosis`), Linear Regression (`Profit` vs. `Net Sales` with ANOVA & coefficients), and a Net Sales Histogram. |

---

##  Tasks & Techniques Implemented

1. **Conditional Formatting:** Automatically highlights the top 10 customers based on total purchase value in `Customer_Analysis`.
2. **What-If Analysis:** Models discount sensitivity and compares Best Case, Base Case, Aggressive Clearance, and Break-Even scenarios in `What_If_Analysis`.
3. **Linear Regression:** Evaluates the relationship between `Profit` (Y) and `Net Sales` (X) using `SLOPE`, `INTERCEPT`, `RSQ`, `STEYX`, and ANOVA metrics in `Statistical_Analysis`.
4. **Descriptive Statistics & Histogram:** Summarizes central tendency, dispersion, and order frequency distribution across sales bins.
5. **Custom Number Formatting:** Displays color-coded up/down arrows (`[Color10]▲ 0.0%;[Red]▼ -0.0%`) for Month-over-Month sales growth on the `Dashboard`.
6. **Dynamic Timestamp:** Uses `=NOW()` in `Dataset` to track the last workbook recalculation time.
7. **High-Value Customer Lookup:** Combines `GROUPBY`-style aggregations (`SUMIF`) with `INDEX()` and `MATCH()` to dynamically extract top-spending customer profiles.
8. **Data Visualization & Storytelling:** Pairs Line, Bar, and Pie charts with concise executive takeaways on the `Dashboard`.

---

##  How to Use

1. Open **`PR2_Analyzer_Dashboard.xlsx`** in Microsoft Excel (or Google Sheets / LibreOffice Calc).
2. Enable editing/content if prompted so dynamic formulas (`NOW()`, `SUMIF`, `INDEX/MATCH`, `SLOPE`, `RSQ`) recalculate automatically.
3. Navigate to the **`Dashboard`** tab first for the high-level executive summary, then explore supporting tabs for underlying calculations and statistical outputs.

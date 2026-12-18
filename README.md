# E-Commerce Sales Performance Analysis

A data analytics project exploring e-commerce sales, profit, product
performance, customer activity, and regional trends using **Python** and
**Tableau**.

## 1. Project Overview

This project analyzes transaction-level e-commerce data across products,
sub-categories, customers, states, and time. Python is used for
exploratory data analysis (EDA) and visualizations, while Tableau
presents the results in an interactive dashboard.

The goal is to turn transaction data into useful business insights that
support better sales, inventory, and profitability decisions.

## 2. Business Problem

Managers need a consolidated view of sales and profit. Looking only at
revenue can hide important differences: a category may generate high
sales without generating the highest profit, and some sub-categories may
generate losses.

This project answers questions such as: - Which categories generate the
highest sales and profit? - Which states contribute the most sales and
profit? - How do sales and profit change over time? - Who are the top
customers by sales? - Which sub-categories are profitable, and which
need attention?

## 3. Dataset

**Input file:** `Cleaned_Data(2).csv`

  Column         Description
  -------------- ---------------------------------
  Order ID       Order identifier
  Order Date     Order date
  CustomerName   Customer name
  State          State associated with the order
  City           City associated with the order
  Amount         Sales amount
  Profit         Profit or loss amount
  Quantity       Units sold
  Category       Product category
  Sub-Category   Product sub-category
  Year           Order year
  Month          Month number
  Month_Name     Month name
  Quarter        Calendar quarter
  Day            Calendar day-related field

The supplied file is already a cleaned dataset. The original raw dataset
and detailed cleaning log were not provided. The supplied CSV was
checked for missing values and fully duplicated rows; both checks
returned zero.

## 4. Tools & Libraries

-   Python
-   Pandas --- data loading, inspection, grouping, and summaries
-   NumPy --- numerical operations
-   Matplotlib --- charts and plots
-   Seaborn --- statistical visualizations and heatmap
-   Jupyter Notebook --- interactive analysis
-   Tableau --- interactive dashboard and reporting

## 5. Project Workflow

1.  Load the supplied cleaned CSV into Python.
2.  Inspect dataset dimensions, columns, data types, missing values, and
    duplicate rows.
3.  Parse the order date for time-based analysis.
4.  Calculate key performance indicators (KPIs).
5.  Analyze sales and profit by category, sub-category, state, month,
    and customer.
6.  Create Python visualizations to explore distributions, trends,
    relationships, and outliers.
7.  Build an interactive Tableau dashboard with KPI cards, filters, and
    charts.
8.  Summarize findings and propose business recommendations.

## 6. Key Performance Indicators

  KPI              Calculation
  ---------------- ------------------------------
  Total Sales      `SUM(Amount)`
  Total Profit     `SUM(Profit)`
  Total Quantity   `SUM(Quantity)`
  Total Orders     Distinct count of `Order ID`

**Important:** Total Orders should use a distinct count
(`COUNTD([Order ID])` in Tableau), because one order can appear on
multiple transaction rows.

## 7. Python Analysis & Visualizations

The analysis includes: - Descriptive statistics and overall KPIs - Sales
and profit by product category - Sales and profit by state - Monthly
sales and profit trends - Top 10 customers by sales - Sales and profit
by sub-category - Sales distribution histogram - Sales vs. profit
scatter plot - Correlation heatmap - Profit box plot by category to
inspect spread and potential outliers

## 8. Tableau Dashboard

The dashboard provides an interactive summary of business performance.

### KPI Cards

-   Total Sales
-   Total Profit
-   Total Quantity
-   Total Orders

### Filters

-   Month-Year
-   Category
-   Sub-Category
-   State

### Dashboard Charts

-   Sales by Category
-   State-wise Sales
-   Monthly Sales Trends
-   Profit by Category
-   Top 10 Customers
-   Sales by Sub-Category
-   Profit by Sub-Category

Use the filters to focus on a time period, product group, or state. The
KPI cards and charts help compare performance from different
perspectives.

## 9. Key Findings

The supplied dataset analysis identified these patterns: -
**Electronics** records the highest category sales. - **Clothing**
records the highest category profit and quantity sold. - **Madhya
Pradesh** records the highest state sales. - **Maharashtra** records the
highest state profit. - **January 2019** records the highest monthly
sales. - **November 2018** records the highest monthly profit. -
**Printers** leads sub-category sales and profit. - **Tables** records
the largest sub-category loss and should be investigated.

These are descriptive findings; they do not by themselves establish why
the patterns occurred.

## 10. Business Recommendations

1.  Review pricing, discounts, procurement costs, and return patterns
    for loss-making sub-categories, especially Tables.
2.  Protect Clothing's profit contribution while monitoring inventory
    and discounting.
3.  Study the factors behind Madhya Pradesh's sales performance and
    Maharashtra's profitability separately.
4.  Investigate the reasons for monthly sales and profit peaks before
    using them to plan future campaigns.
5.  Track customer sales together with product profitability rather than
    relying on revenue alone.

## 11. How to Run the Project

### Requirements

Install Python and Jupyter Notebook. Install the required libraries:

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the notebooks

1.  Keep `Cleaned_Data(2).csv` in the same folder as the notebooks, or
    update the CSV path in the notebook.
2.  Open a terminal in the project folder.
3.  Start Jupyter:

``` bash
jupyter notebook
```

4.  Open and run the EDA notebook.
5.  Open and run the visualization notebook.

### Open the Tableau dashboard

1.  Open the packaged Tableau workbook (`.twbx`) in Tableau Desktop.
2.  If Tableau asks for a data connection, locate `Cleaned_Data(2).csv`.
3.  Confirm that the KPI totals and filters work as expected.

## 12. Project Files

The project folder is expected to contain: - `Cleaned_Data(2).csv` ---
cleaned input dataset - `Data_Analysis_EDA.ipynb` --- exploratory data
analysis notebook - `Data_Visualization.ipynb` --- Python visualization
notebook - `Sales_Dashboard.twbx` --- packaged Tableau workbook -
`Ecommerce_Sales_Project_Report.pdf` --- project report -
`Ecommerce_Sales_Storytelling_Presentation.pptx` --- project
presentation - `Ecommerce_Sales_Project_Documentation.docx` --- project
documentation

If your downloaded files use different names, update this list to match
your final folder.

## 13. Limitations & Future Scope

-   The analysis covers only the date range available in the supplied
    dataset.
-   The dataset does not include enough information to explain campaign
    impact, discount effectiveness, returns, or detailed product costs.
-   The original raw dataset and a step-by-step cleaning log were not
    supplied.
-   Future improvements could include more historical data, discount and
    return information, marketing spend, product cost details, and
    automated dashboard refreshes.

## 14. Conclusion

This project demonstrates an analytics workflow using Python and
Tableau. Python helps explore the data and uncover trends, while Tableau
presents key metrics and findings in an interactive dashboard. Together,
they provide a clear view of sales and profitability and highlight areas
for further business investigation.

------------------------------------------------------------------------

**Project:** E-Commerce Sales Performance Analysis\
**Tools:** Python, Jupyter Notebook, Tableau\
**Dataset:** `Cleaned_Data(2).csv`

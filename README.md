# DAX-calculation-and-Data-visualization
Dax calculation - calculated columns and calculated measures and their data visualization charts attached with this repository








E-Commerce Sales Analysis Using Power BI
DAX Calculations · Interactive Visualization · Business Insights

Project Overview
This project uses Power BI to analyse an e-commerce sales dataset. It
focuses on creating calculated columns and measures with Data Analysis
Expressions (DAX), then presenting sales trends, profitability, target
achievement and business performance through interactive report visuals.

The objective is to demonstrate DAX skills, analytical thinking and
visual storytelling while ensuring that the data model supports accurate
and meaningful reporting.

Dataset
The supplied workbook, Raw dataset.xlsx, contains three worksheets:

Table Fields

list_of_orders Order ID, Order Date, CustomerName,
State, City

order_details Order ID, Amount, Profit, Quantity,
Category, Sub-Category

sales_target Month of Order Date, Category,
Target
The workbook contains 500 rows in list_of_orders, 1,500 rows in
order_details and 36 rows in sales_target (including headers).

Dataset note: The assignment brief describes some attributes as
belonging to List of Orders, but the supplied workbook places Amount,
Profit and Category in order_details. The DAX and table references in
this README follow the supplied workbook structure.

Data Model and Relationships
Before using the calculations, verify the relationships in Power BI
Model view:

Order ID is the matching key between list_of_orders and
order_details.
The monthly target table must align with the sales date and category
dimensions for valid target comparisons.
If a dedicated Date table is used, it should contain a continuous
daily date sequence, be marked as the date table and have an active
relationship to the order-date field.
Verify relationship cardinality, active status and filter direction.
Avoid ambiguous or many-to-many relationships without checking the
data grain.
The Excel workbook contains the source tables; it does not document the
relationship settings configured in the Power BI model.

DAX Calculations
1. Calculated Columns --- order_details
Category Type --- combines Category and Sub-Category.

2.Revenue per Order --- calculates Amount multiplied by Quantity for
each row, as specified in the assignment.

3.Sales Category --- classifies each row by comparing Amount with the
overall average Amount.

2. Measures
Order Count --- counts distinct Order IDs so that multiple product
rows from one order are not counted as separate orders.

Order Count =
DISTINCTCOUNT('order_details'[Order ID])
Average Profit in Delhi --- calculates average row-level profit for
orders whose city is Delhi. This requires the order relationship to
filter order_details.

Average Profit in Delhi =
CALCULATE(
    AVERAGE('order_details'[Profit]),
    'list_of_orders'[City] = "Delhi"
)
Total Sales

Total Sales =
SUM('order_details'[Amount])
YTD Sales --- accumulates Total Sales from the start of the year
through the current date in the filter context.

YTD Sales =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)

Important: The YTD measure assumes a continuous Date table named
Date, containing a [Date] column, marked as the model's date table
and connected through an active date relationship that filters the sales
rows. If your date table has a different name, update the reference.
Verify the date relationship before using this measure.

Required Power BI Visualizations
Visual Purpose

Clustered column chart --- Sales Compare actual sales with targets
Target Achievement by Category for each category.

Donut chart --- Max Profit Margin Show profit-margin contribution or
by Sub-Category comparison across sub-categories.
Confirm the intended meaning of
"max" with the instructor.

Line chart --- Monthly Sales Trend Show how sales change over time.

Scatter chart --- Profit and Compare quantity sold and profit
Quantity by Sub-Category across sub-categories.

Cards --- Total Sales and Target Provide an at-a-glance comparison
of actual sales and target.

Multi-row card --- Minimum Target Display the minimum target in the
relevant segment context.

Matrix --- Sales Performance Compare actual sales and targets by
category and month.

Tree Map --- Geographic Sales Analysis Identify geographic sales patterns.

Tree map --- Sales Distribution by Show the relative sales
Sub-Category contribution of sub-categories.

Funnel chart --- Order Count by Compare order counts across states.
State A bar chart may be easier to
interpret for non-sequential
categories.

Conclusion
This project applies DAX in Power BI to transform e-commerce data into
useful analytical metrics. Calculated columns enrich the order-detail
records, while measures summarise orders, profit and sales over time.
The report visuals provide views of sales targets, monthly performance,
sub-category profitability, geographic distribution and order activity.

Accurate conclusions depend on validated relationships, correct date
handling and consistent measure definitions.

Tools: Microsoft Power BI · DAX · Excel






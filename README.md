## Retail Sales Analysis Dashboard | Excel

## Project Overview

This project focuses on analyzing retail sales data using Microsoft Excel to understand business performance, sales trends, product category performance, and profitability.

An interactive dashboard was developed using PivotTables, PivotCharts, and Slicers to transform raw sales data into meaningful business insights and support data-driven decision-making.

## Business Problem

Retail businesses generate large amounts of sales data, making it difficult to monitor overall performance and identify areas that require improvement.

The objective of this project is to analyze retail sales transactions and answer important business questions:

- What is the overall sales and profit performance?
- Which product categories generate the highest sales?
- Which sub-categories contribute the most to revenue?
- How do sales change over time?
- Which regions perform better in terms of sales and profit?
- How do discounts relate to profitability?

## Project Objectives

- Analyze overall sales and profitability.
- Identify top-performing product categories and sub-categories.
- Understand monthly sales trends.
- Compare regional sales performance.
- Build an interactive Excel dashboard.
- Present business insights through visualizations.

## Dataset Information

Dataset: Retail Sales Dataset

Total Records: 9,994 rows

Total Columns: 11

Dataset Columns

Column| Description
Order ID| Unique order identifier
Customer Name| Name of the customer
Category| Main product category
Sub Category| Product sub-category
City| Customer/order city
Order Date| Date of the order
Region| Sales region
Sales| Sales amount
Discount| Discount percentage
Profit| Profit earned
State| State name

## Tools & Technologies

- Microsoft Excel
- PivotTables
- PivotCharts
- Excel Slicers
- Excel Formulas
- Data Cleaning and Formatting
- Data Visualization

## Data Preparation

The following data preparation steps were considered before building the dashboard:

- Checked the dataset structure and column names.
- Reviewed missing values and duplicate records.
- Converted sales and profit into appropriate numeric formats.
- Standardized the Order Date column for date-based analysis.
- Formatted Discount as a percentage.
- Organized data for PivotTable analysis.

## Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

KPI| Calculation
Total Sales| SUM(Sales)
Total Profit| SUM(Profit)
Total Orders| DISTINCT COUNT of Order ID
Total Customers| DISTINCT COUNT of Customer Name
Average Discount| AVERAGE(Discount)

KPI Results

- Total Sales: 14,956,982
- Total Profit: 3,747,121.20
- Total Orders: 9,994
- Total Customers: 50
- Average Discount: 22.68%

### PivotTables and Visualizations

The dashboard uses PivotTables and PivotCharts to analyze different aspects of retail performance.

1. Monthly Sales Trend

- Chart: Line Chart
- Axis: Order Month
- Values: Total Sales
- Purpose: Analyze monthly sales performance and identify trends.

2. Sales by Category

- Chart: Bar Chart
- Axis: Product Category
- Values: Total Sales
- Purpose: Identify the categories generating the highest revenue.

3. Sales of Sub-Categories

- Chart: Horizontal Bar Chart
- Axis: Sub Category
- Values: Total Sales
- Purpose: Compare sales performance across different sub-categories.

4. Profit by Category

- Chart: Donut Chart
- Legend: Category
- Values: Total Profit
- Purpose: Understand the contribution of each category to overall profit.

5. Sales vs Profit by Region

- Chart: Clustered Column Chart
- Axis: Region
- Values: Total Sales and Total Profit
- Purpose: Compare sales and profitability across regions.

## Interactive Dashboard Features

The dashboard includes interactive slicers to filter the analysis:

- Region

These filters allow users to explore sales and profit performance for selected regions.

Key Business Insights

1. The business generated total sales of approximately 14.96 million and total profit of approximately 3.75 million.
2. Eggs, Meat & Fish recorded the highest sales among the product categories.
3. Snacks generated the highest profit among the categories.
4. The West region recorded the highest sales and profit.
5. The North region contains only one transaction, so its performance should be interpreted cautiously.
6. The dataset covers multiple cities within Tamil Nadu.

## Conclusion

This project demonstrates how Microsoft Excel can be used to perform retail sales analysis and create an interactive business dashboard.

Through PivotTables, PivotCharts, and Slicers, raw transactional data was transformed into meaningful visual insights.

The dashboard helps identify high-performing categories, understand regional performance, monitor sales trends, and evaluate profitability.

## Skills Demonstrated

- Data Analysis
- Data Cleaning
- PivotTable Creation
- PivotChart Development
- KPI Reporting
- Dashboard Design
- Business Intelligence
- Data Visualization
- Business Insight Generation

---

## Project Type: Data Analytics | Excel Dashboard

## Tool Used: Microsoft Excel

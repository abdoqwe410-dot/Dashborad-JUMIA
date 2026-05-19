JUMIAO Sales & Performance Analytics Dashboard
Project Overview
An end-to-end Business Intelligence solution designed to analyze sales performance, discount impact, and geographical trends for JUMIAO. The project transforms raw transactional data into actionable insights, enabling leadership to optimize pricing strategies, identify profitable segments, and understand regional performance.

Business Problem:JUMIAO needed a centralized view to understand:

How are sales and profit trending over time?
What is the impact of discount strategies on profitability?
Which states and product categories are the top/lowest performers?
Data Source:

~10,000 transaction records (2011 - 2014)
Processed and modeled using Excel and Power BI
Tools & Technologies
Tool	Purpose	Key Features Used
Excel	Data profiling, cleaning, and preprocessing	Power Query, Data Validation, PivotTables
Power BI	Data modeling, DAX calculations, and visualization	Star Schema, DAX Measures, Map Visuals, Drill-through
Data Modeling
A robust data model was built in Power BI to ensure optimal performance and accurate filtering. Bridge tables were used to handle many-to-many relationships effectively.

Data Model

Tables Included:

CRM: Customer details and names.
Orders: Transactional facts (Order ID, Dates, Revenue, Profit).
Products: Product hierarchy (Category, Sub-Category, Product Name).
Bridge Tables: Locations bridge, Orders bridge, Products bridge, Merge1 (for seamless filtering).
Key Performance Indicators (KPIs)
Tracked centrally on the Overview Dashboard:

Total Customers: 797
Total Orders: 9.99K
Net Revenue: $9.89M
Net Profit: $1.75M
Average Order Value (AOV): $989.87
Profit Margin: 18%
Dashboard Walkthrough
1. Overview Dashboard
Overview

KPI Cards: High-level snapshot of business health.
Total Customers by Year: Line chart showing steady customer acquisition growth from 2011 to 2014.
Financial Trends: Combo chart visualizing Net Revenue, Net Profit, and Profit Margin by year, highlighting that while revenue is growing, profit margin needs monitoring.
2. Discount Analysis Dashboard
Discount

Orders by Discount Bucket: Breakdown of order volume by discount percentage (No Discount, 0-10%, 10-30%, 30%+).
Profit Margin by Discount Bucket: A critical visualization showing the destructive impact of high discounts on profitability (30%+ discounts result in a negative profit margin of -0.37).
3. Geography Dashboard
Geography

Revenue by State: Bar chart highlighting top-performing states (California: $1.97M, New York: $1.10M, Texas: $0.70M).
US Map: Spatial visualization of sales concentration with category filtering (Furniture, Office Supplies, Technology).
4. Categories Dashboard
Categories

Revenue Treemap: Breakdown of Net Revenue by Category and Sub-Category.
Profit by Category: Office Supplies lead in profit ($0.83M), followed by Technology ($0.62M) and Furniture ($0.51M).
Profit by Sub-Category: Detailed view of bottom-performing sub-categories (e.g., Copiers, Labels, Bookcases) requiring pricing or cost review.
Key Insights & Recommendations
1. The Discount Trap: High Discounts Destroy Profitability
Finding: Orders with no discount yield a 29% profit margin. However, orders with discounts of 30% or more generate a negative profit margin (-37%).
Action: Implement strict approval workflows for discounts exceeding 20%. Re-evaluate the pricing strategy for the "30%+" discount bucket, as it is driving significant revenue loss.
2. Category Profitability Imbalance
Finding: While Furniture generates substantial revenue, its net profit ($0.51M) is significantly lower than Office Supplies ($0.83M). Sub-categories like Bookcases and Supplies are dragging down overall profitability.
Action: Investigate shipping and operational costs for Furniture. Consider dropping or repricing low-margin sub-categories.
3. Geographical Concentration
Finding: Over 38% of Net Revenue comes from just three states: California, New York, and Texas.
Action: Capitalize on strong markets with localized promotions (without deep discounts). Conduct market research to understand why other states are underperforming and develop targeted acquisition strategies.

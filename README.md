# Meridian Retail Dashboard Project

A one page Excel dashboard that shows how a Retail Company performed from Jan to October 2026.

## The problem

The business manager wanted to know:

- The Sum of Net Revenue
- The Estimated Gross Profit
- The Total Number of Orders
- The Total Quantity Sold

## The data

- Course dataset (fictional training data)
- Number of rows: 397 Sales Orders
- Columns used: Order_ID, Order_Date, Customer_ID, Customer_Segment, State, Product_Category, Product_Name, Quantity, Unit_Price_NGN, Unit_Cost_NGN, Discount_Rate, Payment_Method, Sales_Channel, Gross_Sales, Month, Discount_Amount, Net_Revenue, Total_Cost, Estimated_Gross_Profit, Profit_Margin_(%).
- Time period: Jan to October 2026

## What I did

1. Cleaned the data, recorded changes in a cleaning log and created the relevant PivotTables and PivotCharts,
2. Built KPI cards: Sum of Net Revenue, Estimated Gross Profit, Total Number of Orders, Total Quantity Sold,
3. Made six charts: Sum of Revenue by Month, Sum of Net Revenue and Estimated Gross Profit by State,Sum of Net Revenue and Estimated Gross Profit by Product Category, Net Revenue per Customer Segment, Net Revenue per Payment Method, Net Revenue per Sales Channel.
4. Added State and Product_Category slicers connected to each chart.

## Dashboard

![Dashboard](mrdashboard.png)

## Key findings

- **Months:** October's revenue is N1,097,230 (11.63%) while March's revenue is N564,240 (5.98%)
- **Customer_Segment:** Corporations generated N3,262,820 (34.60%), Individuals generated N3,077,890 (32.64%).
- **State:** Lagos generates N2,879,060 in revenue and N973,860 in Gross Profits. Abuja (FCT) generated N697,895 in revenue and N239,795 in Gross profits.
- **Product_Category:** Electronics generated 41.97% of the total revenue (N3,957,625), while Personal Care generates 9.61% of the total revenue (N906,273).

## Recommendations

1. Because October has the highest revenue, while March has the lowest revenue, I recommend to find out what factors influence the higher revenue in October and apply them in March so that March’s revenue can grow.
2. Because Electronics Category generates the highest revenue, while the Personal Care Category generates the lowest revenue, I recommend to create deals attaching the purchase of Electronics to the purchase of Personal Care items., so that the weakest category can grow.
3. Because Corporations generate the most of the revenue, while Individuals generate the least, I recommend that incentives should be given to individuals to encourage them to spend more.

## Limits

- Only 397 records within 10 months, patterns may change with more data.
- This is a fictional training data.
- Some records need verification from the Manager.

## Files

- [Excel workbook](meridian_retail.xlsx)
- [Dashboard PDF](mrdashboard.pdf)

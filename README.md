# Amazon India Sales Dashboard

**Student:** Aditya Singh  
**Tool Used:** Microsoft Excel

## 1. Project Overview
This project analyses Amazon India sales data using Microsoft Excel to understand sales performance, profitability, order trends, product demand, payment methods, fulfilment and order status. An interactive dashboard presents the analysis through KPI cards, charts and filters.

## 2. Dataset
- **Total Records:** 10,000
- **Total Columns:** 13
- **Date Range:** 1 January 2024 – 30 August 2026
- **Data Includes:** Order details, product categories, quantity, sales, profit, payment methods, fulfilment, order status and shipping states.

## 3. Data Preparation
Reviewed missing values, duplicate records, column names, data types and date information. The dataset review reported **0 missing values** and **0 duplicate rows**.

## 4. KPI Definitions
- **Total Sales:** SUM(Total_Sales_INR)
- **Total Profit:** SUM(Profit_INR)
- **Total Orders:** COUNT(Order_ID)
- **Total Units Sold:** SUM(Quantity)
- **Average Order Value (AOV):** Total Sales ÷ Total Orders
- **Profit Margin:** (Total Profit ÷ Total Sales) × 100

## 5. Dashboard Preview
The Excel dashboard includes KPI cards, charts and filters for exploring sales and business performance.

<!-- Add your dashboard screenshot to the repository and replace dashboard.png below with its exact file name. -->
## 5. Dashboard Preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings
- **Total Sales:** ₹15,57,89,893.89
- **Total Profit:** ₹3,31,67,008.49
- **Highest-Sales Category:** Electronics & Mobiles (about ₹12.36 crore)
- **Highest-Sales State:** Maharashtra (about ₹2.96 crore)
- **Top Payment Method by Sales:** UPI (about ₹7.85 crore)
- **Fulfilment Highlight:** Amazon FBA contributes about ₹10.75 crore in sales.
- The dataset contains **500 cancelled orders** and **485 returned orders**.

## 7. Recommendations
- Prioritise the Electronics & Mobiles category and review its sales performance.
- Analyse cancelled and returned orders to investigate possible causes.
- Review high-performing states and payment methods to identify opportunities to improve sales and service.

## 8. How to Use the Dashboard
1. Download the Excel workbook from this repository.
2. Open it in Microsoft Excel.
3. Use the available filters and slicers to explore the dashboard.
4. Select different categories, states, dates or order details to view the corresponding results.

## 9. Limitations
The analysis is limited to the available dataset. It does not establish the reasons for cancellations or returns, provide detailed customer-level behaviour, or forecast future sales.

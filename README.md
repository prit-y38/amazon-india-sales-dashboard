Amazon India Sales Dashboard
Student: Prity Singh  |  Tool used: Excel (data cleaning in Python, Google Colab)
1. Project overview
    This project focuses on analysing Amazon India sales data to understand business performance, sales trends, product performance and customer order behaviour.
    An interactive Excel dashboard has been developed to track key performance indicators (KPIs) and provide useful business insights through charts, pivot tables and slicers.
2. Dataset
10,000 rows, 13 columns, 1 January 2024 to 30 August 2026
The brief asks for: overall sales and profit; category and product performance; order status and revenue loss; payment, fulfilment and state performance
3. Data preparation
Checks done: no missing values, no duplicate rows, order date converted from text to date
Fields I created: Month_Year, Net_Sales_INR
Cancelled and returned orders: they are included in Total Sales, excluded from Net Sales, and carry zero profit in the dataset
4. KPI definitions
Total Sales: ₹15.58 Crore
Net Sales: ₹14.01 Crore
Total Profit: ₹3.32 Crore
Profit Margin: 23.67%
Total Orders: 10,000
Units Sold: 24,926
Average Order Value: ₹15,579
Return Rate: 4.85%
Cancellation Rate: 5.00%
Lost Sales: ₹1.56 Crore

Key formulas:

   Profit Margin % = (Total Profit / Net Sales) × 100
   Return Rate % = (Returned Orders / Total Orders) × 100
   Cancellation Rate % = (Cancelled Orders / Total Orders) × 100
   Average Order Value = Total Sales / Total Orders
5. Dashboard preview
![Dashboard](screenshots/dashboard.png)
6. Key findings
The dashboard reports total sales of ₹15.58 Crore and net sales of ₹14.01 Crore.
Total profit is ₹3.32 Crore, with a reported profit margin of 23.67%.
Out of 10,000 orders, 8,147 were delivered, 868 were shipped, 485 were returned and 500 were cancelled.
The return rate is 4.85%, while the cancellation rate is 5%.
Laptop Backpack is the leading product in the Top 10 Products by Sales chart.
7. Recommendations
Focus on improving the performance of high-selling product categories and products.
Analyse returned and cancelled orders to identify possible reasons and reduce lost sales.
Monitor state-wise sales performance to identify opportunities for business growth.
Improve fulfilment and payment strategies based on dashboard insights.
8. How to use the dashboard
Use the Category, Year and State slicers to filter. Use the clear-filter button on a slicer to see all data again.
9. Limitations
2026 data ends on 30 August, so its full-year total cannot be compared with 2024 or 2025
The analysis is based on the available Amazon India sales dataset. The findings are limited to the available records and business metrics. Further analysis may be required to understand customer behaviour and the reasons behind returns and cancellations.

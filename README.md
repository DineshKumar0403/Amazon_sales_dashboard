# Amazon_sales_dashboard
Developed an interactive Amazon Sales Dashboard using Microsoft Excel to analyze sales performance, profitability, order trends and product performance. The dashboard uses sales data containing 10,000 order records to generate meaningful business insights through KPI indicators, charts, pivot tables and data analysis

# Amazon India Sales Dashboard
**Student:** Dinesh Kumar N | **Tool used:** Microsoft Excel

1. Project overview 
This dashboard summarises Amazon India order data so that a sales or operations manager can see where revenue and profit come from. It helps decide which categories and states to focus on.

2. Dataset
10,000 orders, 13 columns, dated 1 January 2024 to 30 August 2026. Columns cover order ID and date, category, product, quantity, unit price, discount, sales, profit, payment method, fulfilment type, order status and shipping state.

3. Data preparation
- Checks done: no missing values, duplicate rows or duplicate order IDs. Sales matched Quantity × Unit Price × (1 − Discount) within ₹1. No negative profit. Order dates are stored as text (YYYY-MM-DD).
- Fields I created: Order_Count (1 per order), used to count orders in the pivot.
- Cancelled and returned orders: dashboard totals include all statuses. These orders carry zero profit but still have a sales value, so realised sales (Delivered + Shipped) are about ₹14.01 Cr against ₹15.58 Cr total.

4. KPI definitions
- Total Sales = SUM(Total_Sales_INR)
- Total Profit = SUM(Profit_INR)
- Total Orders = count of orders
- Total Units Sold = SUM(Quantity)
- Profit Margin % = Total Profit / Total Sales
- Average Order Value = Total Sales / Total Orders
- Return Rate % = Returned orders / Total orders (4.85%)
- Cancellation Rate % = Cancelled orders / Total orders (5.00%)

5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

6. Key findings
- Electronics & Mobiles gives 79.3% of sales (₹12.36 Cr) from 30.5% of orders.
- Maharashtra, Karnataka and Delhi together give 49.0% of sales.
- 9.85% of orders are cancelled or returned, worth ₹1.56 Cr (10.0% of sales).
- Sales for January to August 2026 were about 7.5% higher than the same months of 2025. July 2026 was the highest month (₹64.4 lakh).
- UPI is the largest payment method (50.4% of sales), and Amazon (FBA) fulfils 69.0% of sales.

7. Recommendations
- Protect Electronics stock and delivery quality, and grow Home & Kitchen (11.5% of sales) to reduce dependence on one category.
- Record reasons for cancellations and returns, starting with Seller Flex and Merchant (FBM), where the combined rate is about 11% against 9.3% for FBA.
- Focus campaigns on the top three states, and test offers in Rajasthan, Kerala and Gujarat, which have the lowest sales.

8. How to use the dashboard
- Slicers for Category, Order Status and Payment Method filter the dashboard. The clear-filter icon on each slicer resets it.

9. Limitations
- The dashboard page does not yet show a monthly trend, top products, return and cancellation rates, payment method or fulfilment views. The data has no cost breakdown or return reasons, and 2026 is a partial year.

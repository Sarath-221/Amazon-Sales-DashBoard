# Amazon India Sales Performance Dashboard (Power BI)

An interactive 4-page Power BI dashboard analysing 10,000 Amazon India orders (Jan 2024 – Aug 2026) to answer a simple business question: **what is driving sales and profit, and where are we losing revenue to cancellations and returns?**

> Add screenshots here: `images/overview.png`, `images/category.png`, `images/orders.png`, `images/region.png`

## Dataset

| Item | Detail |
|---|---|
| Rows | 10,000 orders (one row per order, no duplicates or nulls) |
| Period | 1 Jan 2024 – 30 Aug 2026 |
| Columns | Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State |
| Coverage | 5 categories, 25 products, 10 states, 5 payment methods, 3 fulfillment types |

## Dashboard pages

1. **Overview**: headline KPIs (Total Sales, Profit, Units Sold, Avg Order Value), monthly profit trend and a month slicer.
2. **Category & Products**: sales by category, profit % by category, units sold by category, top 5 products.
3. **Orders & Returns**: total, cancelled, returned and shipped orders, cancelled and returned rates, and an order status breakdown.
4. **Region & Payments**: sales and profit by state, orders by state, sales and profit by payment method and fulfillment type.

## Key measures (DAX)

```DAX
Total_sales     = SUM ( Sheet1[Total_Sales_INR] )
Profit          = SUM ( Sheet1[Profit_INR] )
Units_sold      = SUM ( Sheet1[Quantity] )
total_orders    = COUNT ( Sheet1[Order_ID] )
Avg_order_value = [Total_sales] / [total_orders]
Profit %        = [Profit] / [Total_sales]
Cancelled_Count = CALCULATE ( DISTINCTCOUNT ( Sheet1[Order_ID] ), Sheet1[Order_Status] = "Cancelled" )
Returned_Count  = CALCULATE ( DISTINCTCOUNT ( Sheet1[Order_ID] ), Sheet1[Order_Status] = "Returned" )
Cr              = [Cancelled_Count] / [total_orders]
Rr              = [Returned_Count] / [total_orders]
```

## Key insights

- **Scale:** ₹15.58 crore in sales and ₹3.32 crore in profit across 10,000 orders, a **21.3% profit margin** and an average order value of about ₹15,579.
- **Electronics dominates:** Electronics & Mobiles brings in about **79% of sales** (₹12.36 crore) from just 3,045 orders. Pantry & Groceries has 988 orders but under 1% of sales.
- **Margins are flat across categories** (about 21%), so growth comes from volume and order value, not from a single high-margin category.
- **Top states:** Maharashtra, Karnataka and Delhi together contribute about 49% of sales. Telangana ranks 6th.
- **UPI leads payments:** about 50% of orders and 50% of sales. Cash on Delivery is still 15% of orders.
- **Fulfillment:** Amazon FBA handles about 69% of sales. Merchant (FBM) has the lowest margin at 20.3%.
- **Order health:** 81.5% of orders are delivered, 8.7% shipped, **5.0% cancelled and 4.85% returned**. Cancelled and returned orders carry zero profit and account for about 10% of gross sales (₹1.56 crore).

## Tools

Power BI Desktop, DAX, data modelling and visual design (KPI cards, clustered column and bar charts, line chart, pie chart, slicers).

## Files

- `Amazon_DashBoard1.pbix`: the Power BI report
- `images/`: dashboard screenshots

## Author

Sarath Kumar Reddy: [LinkedIn](https://www.linkedin.com/in/sarathkumarreddy/)

# KPI & Metric Dictionary: Veloce Platform

| Metric Name | Business Definition | Mathematical Calculation / Logic | Power BI Target Location |
|---|---|---|---|
| **Gross Merchandise Value (GMV)** | Total sales value of all delivered order items | `SUM(olist_order_items[price])` where `order_status = "delivered"` | Page 1 (Executive Overview) |
| **Delivered Orders** | Total distinct orders successfully delivered | `DISTINCTCOUNT(olist_orders[order_id])` where `order_status = "delivered"` | Page 1 (Executive Overview) |
| **Average Order Value (AOV)** | Average product revenue per delivered order | `GMV / Delivered Orders` | Page 1 (Executive Overview) |
| **Freight Share %** | Proportion of total order value attributable to shipping | `SUM(freight_value) / (SUM(price) + SUM(freight_value)) * 100` | Page 1 (Executive Overview) |
| **Avg Delivery Days** | Mean transit days from purchase to customer delivery | `AVERAGE(order_delivered_customer_date - order_purchase_timestamp)` | Page 2 (Logistics & SLA) |
| **Late Delivery Rate %** | Share of delivered orders arriving after estimated SLA date | `Orders (delivered_customer_date > estimated_delivery_date) / Delivered Orders * 100` | Page 2 (Logistics & SLA) |
| **Cancellation Rate %** | Share of total marketplace orders marked as canceled | `DISTINCTCOUNT(canceled order_id) / DISTINCTCOUNT(all order_id) * 100` | Page 3 (Order Defects & Risk) |
| **Avg Dispatch Hours** | Mean merchant handoff time from approval to carrier | `AVERAGE(order_delivered_carrier_date - order_approved_at)` in hours | Page 3 (Order Defects & Risk) |
| **Seller SLA Breach %** | Share of orders exceeding the 48-hour merchant dispatch target | `Orders (dispatch_hours > 48) / Total Dispatched Orders * 100` | Page 3 (Order Defects & Risk) |
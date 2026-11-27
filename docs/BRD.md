# Business Requirements Document (BRD): Veloce E-Commerce Operations & SLA Intelligence Platform

## 1. Executive Summary & Project Objective
**Veloce** is a Power BI Business Intelligence solution built on the Brazilian Olist e-commerce dataset (2016–2018, 100K+ orders). The platform provides executive and operational stakeholders with visibility into marketplace revenue performance, interstate carrier Service Level Agreement (SLA) breaches, and merchant fulfillment bottlenecks.

## 2. Stakeholder Personas
* **Chief Commercial Officer (CCO):** Monitors GMV, order volume, AOV, freight burden, and top product verticals across states.
* **Head of Logistics & Supply Chain:** Tracks transit lead times against carrier SLA estimates to isolate high-delay regions.
* **Operations Director:** Audits seller dispatch turnaround (`order_approved_at` to `order_delivered_carrier_date`) and order cancellation rates.

## 3. Functional Requirements & Report Scope
* **Page 1 — Executive Marketplace & Commercial Overview:** Displays GMV ($13.22M), Delivered Orders (96K), AOV ($137.04), Freight Share % (14.26%), monthly revenue/volume trends, state-level GMV distribution, and Top 10 product categories.
* **Page 2 — Logistics & SLA Intelligence:** Benchmarks Avg Delivery Days (12.5), Late Deliveries (8K), and Late Delivery Rate % (8.1%) across Brazilian states via trend lines, state rankings, geographic mapping, and a state freight/SLA summary table.
* **Page 3 — Order Defects & Risk:** Tracks Cancelled Orders (625), Cancellation Rate % (0.63%), Avg Dispatch Hours (68.5), Seller SLA Breach % (45.7%), monthly dispatch lead time trends, order lifecycle status breakdown, and a state-level seller SLA matrix.

## 4. Data Scope & Out-of-Scope
* **In-Scope:** Star-schema data model integrating `orders`, `order_items`, `customers`, and `products` tables across 2016–2018.
* **Out-of-Scope:** Real-time API streaming, customer review sentiment NLP, and seller payment disbursement reconciliation.
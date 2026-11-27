# Veloce: Olist Marketplace Operations & Logistics Intelligence

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Project_Status-Completed-0F766E)](#)
[![Data Source](https://img.shields.io/badge/Dataset-Kaggle_Olist-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

An enterprise Business Intelligence and Operations Analytics portfolio project delivering end-to-end operational visibility into Brazilian e-commerce logistics, delivery Service Level Agreement (SLA) breaches, and marketplace growth dynamics.

---

## 📌 Business Problem & Executive Context
Olist operates a nationwide marketplace connecting independent small businesses across Brazil to national retail channels. Operating across Brazil's complex interstate logistics network creates three primary operational vulnerabilities:

1. **Regional SLA Variance:** Unpredictable carrier lead times lead to unmonitored customer delivery delays and platform dissatisfaction.
2. **Fulfillment Lead Time Lag:** Bottlenecks between merchant order approval and carrier dispatch compound shipping risks.
3. **Freight Economics Disparity:** High freight-to-price ratios in distant states suppress conversion and reduce net order profitability.

**Objective:** Design an interactive, executive-grade Power BI dashboard backed by structured Business Analysis deliverables (BRD, KPI Dictionary, Agile Stories) to monitor fulfillment health, enforce carrier SLAs, and optimize regional revenue distribution.

---

## 🏗️ Repository Architecture

```text
├── docs/                     # Formal BA Documentation
│   ├── BRD.md                # Business Requirements Document
│   ├── KPI_DICTIONARY.md     # Business metric definitions & calculation logic
│   └── TRELLO_BACKLOG.md     # Agile user stories & Gherkin acceptance criteria
├── data/
│   ├── raw/                  # Kaggle CSV extracts (.gitignore tracked)
│   └── data_dictionary.md    # Raw data grain, data types, and integrity notes
├── pbix/                     # Power BI report files (.pbix)
├── assets/                   # Architecture diagrams, wireframes, and UI screenshots
├── .gitignore                # Excludes large CSVs and Power BI temp files
└── README.md                 # Project executive summary
```

---

## 📊 Dashboard Preview & Key Insights

### 1. Executive Marketplace & Commercial Overview
* **Headline Metrics:** **$13.22M GMV**, **96K delivered orders**, **$137.04 AOV**, and **14.26% freight share** across 2016–2018.
* **Key Insight:** Revenue scales steadily through 2017 with a sharp Q4 peak in November 2017, led commercially by **São Paulo ($5.1M)**, **Rio de Janeiro ($1.8M)**, and **Minas Gerais**, with **Health & Beauty ($1.23M)** as the top category.

![Executive Marketplace & Commercial Overview](assets/01-executive-overview.png)

### 2. Logistics & SLA Intelligence
* **Headline Metrics:** **12.5 avg delivery days**, **8K late deliveries**, and an **8.1% overall late delivery rate**.
* **Key Insight:** Carrier SLA breaches cluster heavily in northern and northeastern states—led by **Alagoas (23.9%)**, **Maranhão (19.6%)**, and **Piauí (16.0%)**—where long-haul transit distances elevate both freight cost and delay risk.

![Logistics & SLA Intelligence](assets/02-logistics-sla.png)

### 3. Order Defects & Risk
* **Headline Metrics:** **97.02% delivered**, **0.63% cancelled (625 orders)**, **68.5 avg dispatch hours**, and a **45.7% seller SLA breach rate**.
* **Key Insight:** Nearly half of all orders miss internal merchant dispatch cutoffs, revealing seller-side handoff delays as a primary upstream driver of downstream delivery risk.

![Order Defects & Risk](assets/03-order-defects-risk.png)

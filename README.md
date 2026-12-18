# Retail Sales & Profit Performance Dashboard

## 1. The Business Question
Leadership needed clear visibility into retail sales and profitability across regions, product categories, and customer segments. This interactive Excel dashboard answers which areas drive total revenue and profit, where margins are lagging, and how performance trends across the year so managers can focus efforts on the highest-return segments.

## 2. Dashboard Preview
![Executive Dashboard Preview](dashboard_preview.png)

## 3. Key Insights
* **Top-Line Performance & Regional Leader:** The business generated **$2,296,195.59** in total sales and **$286,241.42** in profit (**12.47%** overall margin) across **9,977** orders. The **West** region leads both volume and efficiency with **$725,255.64** in sales and **$108,329.81** in profit (**14.94%** margin), while **Central** posts the lowest regional margin at **7.92%** (**$39,655.88** profit on **$500,782.85** sales)[cite: 17].
* **Furniture Profit Leak:** **Technology** (**$145,454.95** profit, **17.40%** margin) and **Office Supplies** (**$122,364.66**, **17.02%** margin) generate over 93% of total profit. In contrast, **Furniture** earns only **$18,421.81** in profit—a **2.49%** margin—dragging down overall company profitability[cite: 17].
* **Segment Concentration & Peak Months:** **Consumer** orders account for over half of total revenue at **50.55%** (**$1,160,832.77**), followed by **Corporate** (**30.75%**) and **Home Office** (**18.70%**). Monthly revenue peaks in **September** (**$232,204.81** sales / **$40,718.47** profit) and **May** (**$221,862.24** sales / **$29,898.64** profit)[cite: 18].

## 4. Recommended Actions
* **Audit Furniture Pricing & Discounts:** Review discount thresholds and fulfillment costs inside the **Furniture** category (currently at a **2.49%** margin) to eliminate margin-eroding promotions[cite: 17].
* **Replicate West Region Practices in Central:** Benchmark pricing, product mix, and discount policies from **West** (**14.94%** margin) against **Central** (**7.92%** margin) to close the regional profitability gap[cite: 17].
* **Prioritize High-Margin Promotions During Peak Months:** Focus marketing spend on **Technology** and **Office Supplies** ahead of peak demand windows like **May** and **September** to maximize profit lift[cite: 17, 18].

## 5. Technical Stack & Methodology
* **Microsoft Excel:** Single-screen executive layout with dynamic formula-linked KPI cards and formatted visual hierarchy[cite: 16].
* **Power Query (Get & Transform):** Automated ingestion, deduplication, text standardization, data type enforcement, and date/year/month extraction[cite: 15, 22].
* **Pivot Tables & Calculated Fields:** Weighted Profit Margin % calculation and multi-dimensional aggregations across region, category, month, and segment[cite: 17, 18].
* **Interactive Controls:** Slicers (`Category`, `Region`, `Segment`) and an `Order Date` Timeline synced across all visuals via Report Connections[cite: 20].

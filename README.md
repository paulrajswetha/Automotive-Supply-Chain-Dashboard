\# Automotive Supply Chain \& Quality Performance Analytics



\## 📌 Project Overview

This project is an end-to-end Business Intelligence solution built in Power BI to analyze the operational performance of an automotive supply chain. By integrating procurement, quality, and inventory data, this dashboard provides actionable insights into supplier delivery reliability, defect rates, rework costs, and stockout risks.



\## 🛠️ Tech Stack \& Skills

\- \*\*Power BI Desktop:\*\* Dashboard design, data visualization, and interactive UI.

\- \*\*Power Query:\*\* Data cleaning, type transformation, and handling blank values (e.g., open orders).

\- \*\*Data Modeling:\*\* Star schema design connecting 5 core tables (`Suppliers`, `Products`, `PurchaseOrderLines`, `QualityInspections`, `InventorySnapshots`) and a custom `DateTable`.

\- \*\*DAX (Data Analysis Expressions):\*\* Created complex measures for Delivery Delay, On-Time %, Defect Rate, Low Stock flags, and Time Intelligence.



\## 📊 Dashboard Breakdown

The report is divided into four key analytical areas:



1\. \*\*Executive Overview:\*\* A high-level summary of the entire supply chain. It features KPI cards for Total Defect Quantity (3,214), On-Time Delivery (37.08%), Total Rework Cost ($20.48K), Defect Rate (2.76%), Low Stock Products (11), and Total Inventory Value ($293.4K). It also includes charts for monthly order volume and top/bottom supplier performance.

2\. \*\*Supplier Performance:\*\* A dedicated scorecard analyzing supplier reliability. It tracks Late Delivery Lines (341), Average Delivery Delay Days (4.96), and ranks all suppliers by their On-Time Delivery percentage to identify bottlenecks.

3\. \*\*Quality Analysis:\*\* Focuses on manufacturing and component quality. It analyzes 117K inspected units to identify the top defective products (led by \*Wiring Harness\*) and the primary defect categories (led by \*Material\* and \*Assembly\* defects).

4\. \*\*Inventory \& Procurement:\*\* Monitors stock health and financial exposure. It highlights products that have fallen below their reorder points and visualizes the Closing Stock Units to help procurement teams avoid stockouts.



\## 💡 Key Business Insights

\- \*\*Delivery Reliability is Critically Low:\*\* Only \*\*37.08%\*\* of purchase order lines were delivered on time. The average delay for late orders is nearly \*\*5 days (4.96)\*\*, indicating severe supplier bottlenecks.

\- \*\*Quality Bottlenecks:\*\* The overall defect rate is \*\*2.76%\*\*. \*\*Wiring Harnesses\*\* and \*\*Gasket Sets\*\* are the most defective products. Over \*\*20%\*\* of all defects are categorized as "Material" defects, suggesting a need for stricter raw material inspection at the supplier level.

\- \*\*Inventory Risks:\*\* While the total inventory is valued at \*\*$293.4K\*\*, 11 critical components (including \*Wastegate Valves\* and \*Compressor Covers\*) are currently below their reorder point, risking production line stoppages.

\- \*\*Supplier Variance:\*\* There is a massive gap in supplier performance. For example, \*Evergreen Seals\* operates at 60% on-time delivery, while others like \*Delta Thermal Solutions\* sit at just 12.5%.



\## 🚀 Business Recommendations

1\. \*\*Implement a Supplier Scorecard System:\*\* Use the data to hold suppliers accountable. Implement penalty clauses or shift procurement volume to high-performing suppliers (like \*Evergreen Seals\*).

2\. \*\*Root-Cause Analysis on "Wiring Harness" Defects:\*\* The defect rate for this specific part is the highest in the dataset. An engineering audit is required to reduce the $20.48K in rework costs.

3\. \*\*Automate Reorder Alerts:\*\* Set up automated email alerts for the 11 low-stock products to ensure the procurement team restocks them before the production line is affected.



\## 📸 Visual Showcase



\### Executive Overview

!\[Executive Overview](Executive\_Overview.png)



\### Supplier Performance

!\[Supplier Performance](Supplier\_Performance.png)



\### Quality Analysis

!\[Quality Analysis](Quality\_Analysis.png)



\### Inventory \& Procurement

!\[Inventory Procurement](Inventory\_Procurement.png)



\---

\*Created by \[Swetha P]\*


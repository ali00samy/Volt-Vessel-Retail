# Volt & Vessel Retail Intelligence Dashboard

## 📌 Project Overview
This project transforms raw retail data from a hybrid (Online & Physical) gadget store into a strategic decision-making tool. By centralizing data from MySQL and utilizing advanced DAX modeling in Power BI, I identified critical profit drivers and operational inefficiencies that were previously hidden in manual spreadsheets.

---

## 🚀 Key Features & Insights
* **Executive Pulse:** A high-level overview of Revenue (271K), Net Profit (106K), and Profit Margins (39.2%) to track business health at a glance.
* **Profitability Analysis:** Discovered that **Security Cameras** yield high margins despite lower sales volume compared to **Smart Bulbs**, leading to a recommendation to shift 20% of marketing spend to high-margin categories.
* **Operational Efficiency:** Created a heatmap of showroom traffic to optimize employee scheduling, shifting staff from low-traffic Tuesday mornings to peak Friday evening hours.
* **Inventory Optimization:** Isolated "Dead Stock" (items with zero sales in 60+ days), identifying 50,000 EGP in trapped capital for reinvestment.
* **Customer Segmentation:** Performed RFM analysis to isolate the "Top 20%" VIP customers for targeted loyalty campaigns.

---

## 🛠️ Technical Stack
* **Database:** MySQL (Star Schema design with Fact and Dimension tables).
* **BI Tool:** Power BI Desktop.
* **Modeling:** Advanced DAX (Time Intelligence, Ranking, and Iterator functions like `SUMX` and `RELATED`).
* **ETL:** Power Query for data cleaning, standardization, and schema normalization.

---

## 📊 Dashboard Architecture
The report is divided into two primary strategic views:

### 1. Business Performance Overview
* **KPI Cards:** Tracking Total Revenue, Net Profit, Profit Margin %, and Order Count.
* **Revenue vs. Profitability:** Side-by-side comparison of volume vs. actual net gains by category.
* **Hero Products:** Top 5 products contributing to the bottom line (e.g., Ring Video Doorbell Pro, Sonos One).
* **Payment Preference:** Breakdown of customer payment methods (Credit Card, Fawry, Cash).

### 2. Operational Drivers & Risks
* **Decomposition Tree:** Root-cause analysis of profit by location and channel.
* **Staffing Heatmap:** Sales density by day and hour for showroom management.
* **Inventory Health:** Real-time list of low-stock and dead-stock items.

---

## 💡 Strategic Recommendations
1. **Reallocate Budget:** Shift marketing focus from low-margin Lighting to high-margin Security gadgets to increase overall net profit by a projected 12%.
2. **Inventory Liquidation:** Bundle slow-moving Audio products with best-selling items to clear warehouse space and recover capital.
3. **VIP Retention:** Implement a 90-day "re-engagement" campaign for high-value customers identified in the scatter plot analysis to reduce churn.

---

## 📁 Files
- `report.pbix` – Full Power BI report
- `Sample data.csv`
- `README.md` – This documentation

## 📷 Screenshots
<img width="1447" height="808" alt="page 1" src="https://github.com/user-attachments/assets/e3d786b3-8aa6-4430-a508-b727f8b187fe" />
<img width="1438" height="806" alt="Page 2" src="https://github.com/user-attachments/assets/27d6abae-7990-483e-b3f8-8f0998b0eb0d" />
<img width="978" height="783" alt="Screenshot 2026-01-21 123411" src="https://github.com/user-attachments/assets/5ec9dacd-50b2-4f6d-9cff-b1d8f8c380b0" />




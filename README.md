# 🌍 Export Sales & Logistics Performance Dashboard (Power BI)

> An interactive **Power BI** dashboard analyzing global export revenue, net profitability, government export incentives, manufacturing & port expenses, and shipment delivery timeliness across product categories and destination markets (`2023–2026`).

---

## 📸 Dashboard Preview

<img width="1142" height="641" alt="MY FAVOURITE DASHBOARD  19 DEC 2026" src="https://github.com/user-attachments/assets/a83001f4-377a-4117-a246-edad4bf0cab9" />
<img width="981" height="628" alt="MY FAVOURITE DASHBOARD  19 DEC 2026 png  RELATIONSHIP" src="https://github.com/user-attachments/assets/79ac2b03-004a-47a5-af31-3ce47b912177" />




---

## 📊 Executive KPI Snapshot

| Metric | Value | Business Meaning |
| :--- | :---: | :--- |
| 💰 **Total Profit** | **$858.11M** | Net profit after deducting manufacturing, port, freight, and insurance costs (including govt. incentives) |
| 🚢 **Port Charges** | **$25.28M** | Custom House Agent (CHA) clearance and port handling charges |
| 🏭 **Manufacturing Cost** | **$1.26bn** | Total Cost of Goods Sold (`Manufacturing_COGS_USD`) across exported units |
| 🏛️ **Govt Export Incentive** | **$80.05M** | Export rebates/subsidies adding ~9.3% support to overall profit |
| 📦 **Total Units Sold** | **93M** | Total exported unit volume across all shipments |

---

## 🗂️ Data Model (Star Schema)

The report uses a clean **Star Schema** with single-direction `One-to-Many (1 : *)` relationships from the dimension tables to the central fact table:

- **Fact Table:** `Fact_Export_Shipments` (Revenue, COGS, CHA Port Charges, Freight, Insurance, Govt. Incentives, Order Quantities, Dates, and Delivery Timeliness)
- **Dimension Table 1:** `Dim_Product_Master` (Connected via `Product_ID` — Product Categories)
- **Dimension Table 2:** `Dim_Buyer_Port_Master` (Connected via `Buyer_ID` — Destination Countries & Buyer/Port details)

### 🔗 Star Schema Relationship View

![Star Schema Data Model Relationship](data-model.png)

*(Replace `data-model.png` with the exact filename of your uploaded Model View relationship screenshot.)*

---

## 🧮 Key DAX Measure

```dax
Total Profit =
SUM(Fact_Export_Shipments[Gross_Export_Revenue_USD])
+ SUM(Fact_Export_Shipments[Govt_Incentive_USD])
- (
    SUM(Fact_Export_Shipments[Manufacturing_COGS_USD])
    + SUM(Fact_Export_Shipments[CHA_Port_Charges_USD])
    + SUM(Fact_Export_Shipments[Freight_Cost_USD])
    + SUM(Fact_Export_Shipments[Insurance_Cost_USD])
)
```

---

## 📈 Visual Breakdown & Interactive Filters

- **Top 4 Countries by Revenue (USD):** `USA` (**$689.55M**), `United Kingdom` (**$291.54M**), `Germany` (**$255.44M**), and `Australia` (**$184.39M**)
- **Category-wise Profit:** `Bed Linen` (**$295.12M | 34.39%**), `Bedding Fillers` (**$180.1M | 20.99%**), `Quilts & Throws` (**$166.96M | 19.46%**), `Window Furnishings` (**$100.91M | 11.76%**), and `Home Decor` (**$72.54M | 8.45%**)
- **Monthly Revenue vs. Profit Trend:** Tracks monthly revenue and profit stability from January through December
- **Delivery Performance (Units):** `On-Time` (**54M | 58.29%**), `Delayed` (**35M | 37.21%**), and `Pending` (**4M | 4.49%**)
- **Dropdown Slicers:** Dynamic filtering by `Destination Country` and `Year` (`2023–2026`)

---

## 💡 Key Insights & Actionable Recommendations

1. **Core Profit Engines:** `Bed Linen` and `Bedding Fillers` together generate **over 55%** of total profit, while the `USA` alone generates more revenue (**$689.55M**) than the `UK` and `Germany` combined. Prioritize inventory and buyer retention in these segments.
2. **December Seasonal Dip:** Revenue drops sharply in **December ($144M revenue / $55M profit)** after steady performance through November (**$173M**), reflecting post-holiday-season buying slowdown. Introduce early-bird New Year order incentives to smooth Q4 demand.
3. **High Delivery Delay Rate (`37.21%`):** With **35M units** delayed out of **93M**, audit high-delay port routes and CHA clearance bottlenecks to protect key buyer SLAs in the US and Europe.
4. **Role of Export Incentives:** Government export incentives contribute **$80.05M**, meaningfully cushioning manufacturing and logistics costs.

---

## 🚀 How to Use This Project

1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the top-right **Destination Country** and **Year** dropdown slicers to explore country- and year-specific metrics.
4.

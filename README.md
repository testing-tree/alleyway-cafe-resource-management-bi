# Alleyway Specialty Café — Resource Management, Capacity & Demand Analytics (Power BI)

An end-to-end **Power BI & Star Schema analytics project** modeling daily capacity constraints, workforce shift alignment, and forecast-driven waste across 181 days of operations for an anonymized Bangkok specialty café (**99,050 rows across 19 relational tables**).

Designed to answer three core **Resource Management & Operations** questions:
1. **Capacity & CapEx:** *How much revenue is the 50-unit kitchen capacity cap costing us, and does expanding to 70 units pay back?*
2. **Workforce Alignment:** *Where are scheduled labor hours misaligned with customer traffic by day of week and hour of day?*
3. **Forecast Variance & Waste:** *How accurate is a Day-of-Week × Weather forecast baseline, and what drives the residual variance and waste?*

---

## Dashboard Preview

### Page 1 — Capacity Wall & CapEx Decision
![Capacity Wall & CapEx Decision](assets/page1_capacity_capex.png)

### Page 2 — Workforce Scheduling & Demand Alignment
![Workforce Scheduling & Demand Alignment](assets/page2_workforce_alignment.png)

### Page 3 — Forecast Variance, Holiday Shock & Weather Waste
![Forecast Variance, Holiday Shock & Weather Waste](assets/page3_forecast_waste.png)

---

## Key Analytical Findings (In This Dataset, H1 2025)

| Focus Area | Verified Metric | Business Implication & Action |
|---|---|---|
| **Kitchen Capacity Wall & Waste Split** | **137 / 181 days (75.7%)** hit the 50-unit Banoffee ceiling; **455,616 THB** net unserved est. revenue (1,808 units) = **241,164 THB** pure capacity gap (957 units, **53%**) + **214,452 THB** waste (851 units, **47%**) | **Waste accounts for 47% of total unserved revenue** — nearly equal to the pure capacity gap (1.12×). Rather than jumping straight into a $5,000 USD kitchen renovation (**22.1-month payback**, -44.9% 1Y ROI, +10.2% 2Y ROI), fixing rain-adjusted baking first recovers almost half of lost revenue at zero CapEx. |
| **Hourly Shift Handover Cliff** | Peak rush at **13:00–14:00** hits **14.81 completed orders/staff-hr** (**2.2×** the 6.76 store avg) as morning shift ends (`426 → 182` staff-hrs); **17:00–18:00** overlap sits at **3.44 orders/staff-hr** | **Zero-cost rebalance:** Shift 1 overlap hour from `17:00–18:00` to `13:00–14:00` to eliminate the midday bottleneck without adding payroll. |
| **Day-of-Week Staffing Mismatch** | **Monday** is overstaffed (**12.1%** orders vs. **15.4%** hours, Index **0.79**, 5.31 orders/hr); **Sat/Sun** are understaffed (**17.4% / 16.7%** orders vs. **14.4% / 13.7%** hours, Index **1.21–1.22**) | **Zero-cost rebalance:** Reallocate 10–15% of Monday scheduled hours to Saturday and Sunday. |
| **Weather-Driven Waste & Holiday Shock** | **Rainy-day waste = 12.74%** vs. **Sunny = 8.69%** (+4.05 pp); DOW × Weather baseline achieves **17.19% MAPE**, missing **Songkran (Apr 13: +27.4 units above baseline, 43 lost units in 1 day)** | Afternoon rain depresses walk-ins after morning batches are already baked. Adding calendar/holiday flags and split morning/midday batching cuts waste prior to CapEx. |
| **Inventory Health** | **0** ingredients below reorder level at period end; **2** on watchlist (`<=1.5×` reorder: Whole Milk `1.13×`, Baking Powder `1.48×`); **23** healthy across **95** consolidated POs | Supply chain is stable with zero stockouts; monitor dairy and baking powder buffers ahead of weekend peaks. |

> **Currency & Metric Scope Note:** Operational H1 metrics are denominated in **Thai Baht (THB)** and represent **estimated revenue lost** (not profit lost). Case-study CapEx renovation figures ($5,000 investment, +$7.55/day profit) are denominated in **USD** and kept strictly separate from THB operational totals.

---

## Data Architecture (Star Schema)

Rather than loading all 19 OLTP tables into a snowflake web, the Power BI model consolidates the **9 operational CSVs** needed for Resource Management into a clean **single-direction Star Schema** (`1-to-Many`), joined by two generated dimensions (`DimDate` with embedded `WeatherCondition`, and `DimHour`):

```mermaid
erDiagram
    DimDate ||--o{ FactDailyDemand : "demand_date"
    DimDate ||--o{ FactProductionBatch : "production_date"
    DimDate ||--o{ FactOrders : "order_date"
    DimDate ||--o{ FactShifts : "shift_date"
    DimDate ||--o{ FactShiftHours : "shift_date"
    DimHour ||--o{ FactOrders : "order_hour"
    DimHour ||--o{ FactShiftHours : "shift_hour"
    DimMenuItem ||--o{ FactProductionBatch : "menu_item_id"
    DimEmployee ||--o{ FactShifts : "employee_id"
    DimEmployee ||--o{ FactShiftHours : "employee_id"
    DimIngredient ||--|| FactInventoryLatest : "ingredient_id"
```

### Technical Highlights
- **Hourly Shift Expansion (Power Query M):** Built `FactShiftHours` (3,296 rows) by expanding each shift's `[start_time]`–`[end_time]` interval into hourly slots using `List.Numbers` + `Table.ExpandListColumn`, enabling exact hourly comparison against completed order timestamps.
- **Context-Transition-Safe Forecast Variance (DAX):** Computed a non-circular `Day-of-Week × Weather` baseline (`Forecast Baseline MAPE % = 17.19%` and `Demand Residual`) using `REMOVEFILTERS(FactDailyDemand)` + `RELATED(DimDate[...])` inside `AVERAGEX`/`SUMX` so row-level evaluation never collapses residuals to zero.
- **Reproducible PBIP / Theme Engineering:** Report layout and styling are backed by a custom executive JSON theme (`Alleyway_Executive_Theme.json`) and PBIP/TMDL source definitions for clean version control.

---

## Data Quality & Governance Decisions

The dataset deliberately embeds real-world operational anomalies; every cleaning decision is documented and auditable:

| Issue Identified | Scope | Handling Decision in Power Query / DAX |
|---|---|---|
| **Cancelled orders with payment records** | 283 of 22,548 orders (1.25%) | Retained in raw table; explicitly filtered to `status = "completed"` (22,265 orders) in DAX so cancelled orders never inflate labor load. |
| **Missing weather records** | 12 of 181 days (6.6%) | Left-joined into `DimDate[WeatherCondition]` and labeled `"missing"` via `COALESCE` rather than dropped, preserving 100% reconciliation with total production (8,694) and waste (851). |
| **Empty strings in nullable keys** | `order.table_id`, `order.weather_id` | Converted `""` to true `null` in Power Query to prevent text-key pollution. |
| **Overlapping shift entries** | 7 of 611 shift records (1.1%) | Audited and retained to reconcile with raw roster hours (3,296 hrs), with overlap flag documented for payroll review. |
| **Period-end inventory snapshot** | 3,703 ledger events across 25 items | Grouped by `ingredient_id` via `Table.Max([LatestRow], "record_id")` to isolate the exact 25 period-end balances with zero negative stock. |

---

## Repository Structure

```text
alleyway-cafe-resource-management-bi/
├── README.md                                     # Executive overview, findings & technical architecture
├── Alleyway_Cafe_Resource_Management_BI.pbix     # Packaged Power BI Desktop workbook
├── Alleyway_Cafe_Resource_Management_BI.pdf      # Exported 3-page executive PDF report
├── assets/
│   ├── page1_capacity_capex.png                  # Page 1 high-res screenshot
│   ├── page2_workforce_alignment.png             # Page 2 high-res screenshot
│   └── page3_forecast_waste.png                  # Page 3 high-res screenshot
├── theme/
│   └── Alleyway_Executive_Theme.json             # Custom executive Navy/Slate Power BI theme
└── data/
    ├── data_dictionary.md                        # Full schema & v3 metric reconciliation guide
    └── BI_Data.zip                               # Reproducible 19-table CSV dataset (seed 20251125)
```

---

## Data Provenance & How to Refresh

> **Data provenance.** The operational dataset is synthetic and the café name is anonymized (*Alleyway Specialty Café*). Master data (menu, recipes, suppliers, staff) is adapted from a graduate data-management project; the transactional layer was regenerated from a published demand series so that order volume, production batches and labour hours reconcile. Generation is deterministic and reproducible (seed `20251125`). The set deliberately includes missing weather records, duplicate customers, a mid-period menu change, a supplier price increase and a small number of invalid line items, so that cleaning decisions are part of the analysis rather than assumed away.

**Opening / Refreshing Locally:** The `.pbix` workbook loads pre-imported data out of the box (no refresh required to inspect all 3 pages). To re-run Power Query refresh locally, unzip `data/BI_Data.zip` and update the CSV folder path via **Transform data → Data source settings → Change Source**.

---

## Author

**Chenye Du** — MSc Business Analytics (Ivey Business School, Western University)  
Focused on Resource Management, Operational Analytics, and Business Intelligence.

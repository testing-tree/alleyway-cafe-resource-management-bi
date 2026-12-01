# Alleyway Specialty Café — Resource Management, Capacity & Demand Analytics (Power BI)

## Executive Summary & Managerial Recommendations

Across 181 days of H1 2025 operations for an anonymized Bangkok specialty café, **zero-cost operational levers recover nearly half of unserved signature-cake revenue and eliminate peak staffing bottlenecks—making immediate kitchen expansion unnecessary.**

| Managerial Problem | What to Notice & Understand | Recommended Action |
|---|---|---|
| **1. Kitchen Capacity Cap & CapEx** | **137 of 181 days (75.7%)** hit the 50-unit Banoffee ceiling, leaving **455,616 THB** in unserved est. revenue (1,808 units). However, **47% (214,452 THB / 851 units)** is baking waste rather than pure capacity shortage (53% / 241,164 THB), and a $5,000 USD expansion to 70 units takes **22.1 months** to pay back (-44.9% 1Y ROI, +10.2% 2Y ROI). | **Hold $5,000 kitchen CapEx.** Capture zero-cost waste reduction (Page 3) and shift rebalancing (Page 2) first before committing renovation capital. |
| **2. Workforce Shift Alignment** | Peak lunch rush (**13:00–14:00**) hits **14.81 completed orders/staff-hr** (**2.2×** the 6.76 store average) because morning shift handover drops coverage from `426 → 182` staff-hrs, while **17:00–18:00** overlap sits at **3.44 orders/hr**. By day of week, **Monday** is overstaffed (Index **0.79**, 5.31 orders/hr) while **Sat/Sun** are stretched (Index **1.21–1.22**). | **Rebalance existing roster at zero added payroll:** shift 1 overlap hour from `17:00–18:00` to `13:00–14:00`, and reallocate 10–15% of Monday hours to Saturday and Sunday. |
| **3. Forecast Variance & Weather Waste** | **Rainy-day waste reaches 12.74%** vs. **8.69% on sunny days** (+4.05 pp) because fixed morning batches overshoot when afternoon rain slows walk-ins. A Day-of-Week × Weather baseline achieves **17.19% MAPE** but misses calendar surges—most notably **Songkran (Apr 13: +27.4 units above baseline, 43 lost units in 1 day)**. | **Adopt split morning/midday batching** on rain-forecast days and **add holiday demand overrides** to the forecasting baseline. |

*Supporting supply-chain check:* **0** of 25 ingredients sit below reorder level at H1 end (**2** on watchlist `<=1.5×`: Whole Milk `1.13×`, Baking Powder `1.48×`; **23** healthy across **95** consolidated POs).

> **Currency & Scope Note:** H1 operational totals are denominated in **Thai Baht (THB)** and measure **estimated revenue lost** (not profit lost). Case-study CapEx renovation benchmarks ($5,000 investment, +$7.55/day profit) are denominated in **USD** and kept strictly separate from THB operational figures.

---

## Dashboard Walkthrough (30-Second Executive View per Page)

Each report page is structured top-down so a busy executive can scan the **key takeaway and recommended action in 30 seconds**, then drill into supporting visuals and governance notes below.

### Page 1 — Capacity Wall & CapEx Decision
- **Notice:** 75.7% of days hit the 50-unit Banoffee ceiling, totaling **455,616 THB** in unserved est. revenue.
- **Understand:** Waste (**214,452 THB**, 47%) nearly equals the pure capacity gap (**241,164 THB**, 53%), while 50→70 CapEx takes **22.1 months** to pay back.
- **Act:** Defer renovation CapEx until rain-adjusted baking and shift rebalancing capture zero-cost gains first.

![Capacity Wall & CapEx Decision](assets/page1_capacity_capex.png)

### Page 2 — Workforce Scheduling & Demand Alignment
- **Notice:** **13:00–14:00** spikes to **14.81 orders/staff-hr** (2.2× avg) vs. **3.44** at **17:00–18:00**; **Monday** is overstaffed (Index **0.79**) while **Sat–Sun** run stretched (**1.21–1.22**).
- **Understand:** Morning shift handover halves floor coverage (`426 → 182` hrs) right at lunch peak, and static weekday rosters fail to flex for weekend traffic.
- **Act:** Move 1 overlap hour from `17:00–18:00` to `13:00–14:00` and shift 10–15% of Monday hours to Sat/Sun at zero incremental payroll.

![Workforce Scheduling & Demand Alignment](assets/page2_workforce_alignment.png)

### Page 3 — Forecast Variance, Holiday Shock & Weather Waste
- **Notice:** Rainy-day waste reaches **12.74%** (+4.05 pp vs. sunny 8.69%, **214,452 THB** lost), and **Songkran (Apr 13)** spiked **+27.4 units** above baseline (43 lost units in one day).
- **Understand:** Fixed morning baking overshoots when afternoon rain depresses walk-ins, while a pure Day-of-Week × Weather model (**17.19% MAPE**) is blind to calendar holidays.
- **Act:** Split morning/midday baking batches on rain-forecast days and add calendar holiday overrides to the demand baseline.

![Forecast Variance, Holiday Shock & Weather Waste](assets/page3_forecast_waste.png)

---

## Supporting Analytics & Technical Architecture

### Data Model (Single-Direction Star Schema)

Rather than loading all 19 operational tables (**99,050 rows**) into a snowflake web, the Power BI model consolidates the **9 CSVs** required for Resource Management into a clean **single-direction Star Schema** (`1-to-Many`), anchored by two generated dimensions (`DimDate` with embedded `WeatherCondition`, and `DimHour`):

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

### Engineering Highlights
- **Hourly Shift Expansion (Power Query M):** Built `FactShiftHours` (3,296 rows) by expanding each shift's `[start_time]`–`[end_time]` interval into hourly slots using `List.Numbers` + `Table.ExpandListColumn`, enabling exact hourly comparison against completed order timestamps.
- **Context-Transition-Safe Forecast Variance (DAX):** Computed a non-circular `Day-of-Week × Weather` baseline (`Forecast Baseline MAPE % = 17.19%` and `Demand Residual`) using `REMOVEFILTERS(FactDailyDemand)` + `RELATED(DimDate[...])` inside `AVERAGEX`/`SUMX` so row-level evaluation never collapses residuals to zero.
- **Reproducible Theme & PBIR Design:** Report styling is backed by a custom executive Navy/Slate JSON theme (`Alleyway_Executive_Theme.json`) and PBIR report definitions for clean version control.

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
├── README.md                                     # Executive summary, 30-sec walkthrough & architecture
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

**Chenye Du** — MSc in Management (Ivey Business School, Western University)  
Focused on Resource Management, Operational Analytics, and Business Intelligence.

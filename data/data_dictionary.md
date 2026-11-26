# Alleyway Specialty Café — Operational BI Dataset Dictionary (v3)

- **Coverage:** `2025-01-01` to `2025-06-30` (181 days)
- **Scale:** 99,050 rows across 19 relational CSV tables
- **Reproducibility:** Deterministic synthetic generation (seed `20251125`); café identity is anonymized as *Alleyway Specialty Café*.

---

## 1. Table Inventory (19 Tables)

| Table | Granularity | Rows | Notes |
|---|---|---:|---|
| `category` | Category | 6 | Master data |
| `menu_item` | Menu item | 15 | Master data (item 12 discontinued mid-period) |
| `ingredient` | Ingredient | 25 | Master data with `reorder_level` |
| `supplier` | Supplier | 8 | Master data |
| `employee` | Staff member | 8 | Master data (`manager`, `barista`, `chef`, `server`) |
| `dining_table` | Table | 12 | Master data |
| `recipe_item` | Menu × Ingredient | 48 | Per-unit ingredient consumption |
| `weather_record` | Day | 169 | 12 of 181 days intentionally missing (6.6%) |
| `customer` | Customer | 927 | 900 unique + 27 intentional duplicates |
| `order` | Order | 22,548 | 22,265 completed + 283 cancelled (1.25%) |
| `order_item` | Order line | 47,301 | Includes 272 intentional invalid qty (`0` / `-1`) |
| `payment` | Payment | 22,548 | 1:1 with `order` |
| `production_batch` | Day × Item | 362 | Daily Banoffee Cake + Banana Bread batches |
| `shift` | Shift | 611 | 604 base roster shifts + 7 intentional overlaps |
| `inventory_record` | Ledger event | 3,703 | `purchase` / `usage` / `waste`; min balance `6.0` (zero negative stock) |
| `purchase_order` | PO header | 95 | Daily consolidated POs, unique `po_id` |
| `po_item` | PO line | 235 | Zero orphan rows |
| `reservation` | Reservation | 248 | Table reservations |
| `daily_demand` | Day | 181 | Reconciled demand, capacity cap, servable supply & lost units |

---

## 2. Verified Benchmark Metrics (H1 2025)

| Metric | Verified Value |
|---|---|
| Completed Orders / Total Orders | 22,265 / 22,548 (123.0 completed/day) |
| Total Scheduled Labor Hours | 3,296.0 hrs (18.21 hrs/day) |
| Store-Wide Productivity | **6.76 completed orders / labor hr** |
| Peak Hour Bottleneck (`13:00–14:00`) | **14.81 completed orders / staff-hr** (vs. `3.44` at `17:00–18:00`) |
| Banoffee Effective Demand | 9,651 units (53.32/day) |
| Banoffee Produced / Servable | 8,694 / 7,843 units (50-unit cap hit on **137 / 181 days**, 75.7%) |
| Banoffee Wasted / Waste Rate | 851 units (**9.79%**) |
| Est. Revenue Lost — Capacity Gap Only | **241,164 THB** (957 units, **53%**) |
| Est. Revenue Lost — Waste | **214,452 THB** (851 units, **47%**) |
| Est. Revenue Lost — Total Net Unserved | **455,616 THB** (1,808 units) |
| Waste Rate by Weather | Sunny **8.69%** / Cloudy **10.10%** / Rainy **12.74%** / Missing **9.91%** |
| DOW × Weather Baseline MAPE | **17.19%** (Songkran Apr 13 outlier: actual 89 vs. baseline 61.6, **+27.4** residual) |
| Period-End Inventory Health (25 items) | **0** below reorder / **2** watchlist (`<=1.5×`) / **23** healthy |

---

## 3. Intentional Data Quality Anomalies

To mirror realistic operational data cleaning, the dataset deliberately includes:
1. **Missing weather records (12 days / 6.6%)** — retained explicitly as `"missing"` in `DimDate[WeatherCondition]` to preserve 100% total reconciliation.
2. **Cancelled orders with payment rows (283 orders / 1.25%)** — filtered to `status = "completed"` in DAX.
3. **Empty strings in nullable foreign keys** (`order.table_id`, `order.weather_id`) — normalized to `null` in Power Query.
4. **Overlapping shift entries (7 of 611 rows)** — audited and documented.
5. **Holiday demand surge (2025-04-13 Songkran, ×1.55)** — tests non-weather variance detection.
6. **Mid-period menu discontinuation (`menu_item_id = 12`, Apr 1)**, **supplier price increase (`supplier_id = 4`, +12% Mar 1)**, **duplicate customers (27 rows)**, and **invalid order line quantities (272 rows)**.

---

## 4. Import Notes

- Encoding: **UTF-8 with BOM**
- Date format: `YYYY-MM-DD`; Time format: `HH:MM:SS`
- Currency: **Thai Baht (THB)** (distinct from USD CapEx renovation case parameters)

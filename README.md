# Aviation Cost Optimisation

**ABC‑XYZ inventory segmentation, turnover analysis, and capital‑at‑risk reporting for a synthetic aviation spare‑parts portfolio.**

This project builds an end‑to‑end analytical pipeline that enriches a synthetic aviation spare‑parts demand dataset with catalog pricing, then classifies every part using **ABC** (financial contribution) and **XYZ** (demand variability) segmentation — the industry‑standard lens for deciding what to stock, what to hedge, and where working capital is being burned.

The full analysis is delivered as an interactive, formula‑driven Excel workbook (`main.xlsx`) that recalculates dynamically as source data changes.

---

## Key Findings

| Metric | Value |
|---|---|
| Unique parts analysed | **60** |
| Periods analysed | **72 months** (2018‑01 → 2023‑12) |
| Total demand | **44,025 units** |
| Total issues (usage) | **32,196 units** |
| Total stockouts | **1,824 events** |
| Capital tied up at period close | **≈ ₦39.3 M** |
| Cumulative closing capital (all periods) | **≈ ₦3.2 B** |

**Segmentation highlights**

- **25 of 60 parts** classify as **Class A** (top 70 % of usage value); **19 parts** as **Class C** (bottom 10 %).
- **4 parts are AX** — high value, *stable* demand. Safe candidates for **JIT replenishment**.
- **8 parts are AZ** — high value, *erratic* demand (CV > 1.0). These carry **≈ ₦1.08 B in cumulative closing capital** and are the **top priority for safety‑stock review**.
- **ATA 24 (Electrical Power)** has the slowest annual turnover (**1.02×**) and holds **≈ ₦478.9 M** in cumulative closing capital — the single largest drag on the AZ risk pool.

**Annual turnover by aircraft system**

| ATA | System | Turnover | Cumulative Capital |
|---|---|---|---|
| 21 | Air Conditioning | 1.40× | ₦558.1 M |
| 24 | Electrical Power | **1.02×** ⚠️ | ₦478.9 M |
| 27 | Flight Controls | 1.39× | ₦629.1 M |
| 28 | Fuel | 1.18× | ₦349.8 M |
| 32 | Landing Gear | **2.13×** ✅ | ₦239.3 M |
| 49 | APU | 1.43× | ₦350.0 M |

---

## 🗂 Dataset

**Source:** Synthetic Aviation Spare Parts Demand, Inventory, and Stockout Dataset (2018–2026) — see [Data Attribution](#-data-attribution).

| Column | Description |
|---|---|
| `part_id` | 60 SKUs (`P001`–`P060`) |
| `part_class` | `fast_moving` / `intermittent` / `slow_moving` |
| `ata_chapter` | ATA Spec 100 chapter (21, 24, 27, 28, 32, 49) |
| `aircraft_type` | A320 / A321 / B737 |
| `location_id` | BASE_HYD / LINE_DEL / MRO_BLR |
| `period_start_date` | Monthly period (72 months) |
| `demand_quantity` | Requested units |
| `issues_quantity` | Fulfilled units |
| `opening_inventory` / `closing_inventory` | On‑hand stock |
| `stockout_indicator` | 1 = stockout occurred |
| `flight_cycles` | Monthly fleet cycles |
| `lead_time_days` | 15 / 30 / 45 / 60 |
| `unit_cost` | **Synthesised** — see methodology |

**Enrichment (`unit_cost`)** — the source dataset ships without pricing, so the notebook synthesises a deterministic per‑`part_id` cost using class‑based price bands (fast‑moving = consumables, slow/intermittent = repairables & LRUs) and ATA‑chapter multipliers (Landing Gear ×1.5, APU ×1.8) to reflect safety‑critical certification costs. Seeded with `np.random.seed(4)` for reproducibility.

---

## Methodology

### 1. ABC classification — *how much does this part matter financially?*
Parts are ranked by cumulative usage value (`issues_quantity × unit_cost`) and bucketed into:

- **A** — top 70 % of value
- **B** — next 20 %
- **C** — bottom 10 %

### 2. XYZ classification — *how predictable is demand?*
Based on the **coefficient of variation (CV)** of monthly demand:

- **X** — stable (CV low)
- **Y** — variable
- **Z** — erratic (CV > 1.0)

### 3. The ABC‑XYZ matrix
Cross‑tabulating A/B/C against X/Y/Z produces the classic 3×3 matrix of replenishment strategies. The workbook computes counts **and** capital exposure per cell using `COUNTIFS` / `SUMIFS` on the Part Summary table.

### 4. Turnover analysis
Annual turnover per ATA system:

```
Turnover = (Total Issues × 12) ÷ Total Average Inventory
```

### 5. Capital at close vs. cumulative capital
The workbook distinguishes two figures:
- **Capital at close** — inventory value on the final period snapshot (`MAX(period_start_date)`).
- **Cumulative closing capital** — sum across all 72 periods, useful for sizing *total* exposure to a segment over time.

This distinction explains why AZ parts show ≈ ₦1.08 B cumulative while the whole portfolio snapshot is ≈ ₦39.3 M.

---

## Project Structure

```
aviation-cost-optimisation/
├── data/
│   ├── raw/
│   │   └── obj1_synthetic_demand.csv       # Source dataset
│   └── preprocessed/
│       ├── enriched.csv                    # + unit_cost
│       └── PROFILE.md                      # Data-quality report
├── notebooks/
│   └── main.ipynb                          # Enrichment + profiling
├── main.xlsx                               # Analysis workbook (all reports)
├── pyproject.toml                          # uv / PEP 621 project
├── uv.lock
├── ATTRIBUTION.md
├── LICENSE                                 # MIT
└── README.md
```

### Workbook contents

| Sheet / Chart | Purpose |
|---|---|
| `bronze` | Raw data as loaded |
| `silver` | Enriched data (adds `Average_Inventory`, `Capital_At_Close`, ABC‑XYZ columns) |
| `Part Summary` | One row per part — value, capital, segment |
| `Demand_Monthly` | Pivoted monthly demand |
| `ABC_XYZ_Matrix` | 3×3 counts + capital exposure per cell |
| `Executive Summary` | Portfolio KPIs (parts, capital, demand, stockouts) |
| `Turnover Report` | Per‑ATA turnover & capital |
| `Annual Turnover By System` | Bar chart |
| `Capital Tied Up by Aircraft Sys` | Bar chart |

---

## 🚀 Getting Started

### Prerequisites

- **Python ≥ 3.14**
- **[uv](https://github.com/astral-sh/uv)** (recommended) or `pip`
- Excel (or LibreOffice / `openpyxl`) to view `main.xlsx`

### Installation

```bash
git clone https://github.com/samuel-jinadu/aviation-cost-optimisation.git
cd aviation-cost-optimisation

# with uv (uses uv.lock)
uv sync

# or with pip
pip install -e .
pip install ipykernel openpyxl pandas ruff tabulate
```

### Usage

1. **Regenerate the enriched dataset**

   ```bash
   uv run jupyter lab notebooks/main.ipynb
   ```

   Run all cells. This writes `data/preprocessed/enriched.csv` and prints a data‑quality profile.

2. **Open the analysis workbook**

   ```bash
   # macOS
   open main.xlsx
   # Linux
   libreoffice main.xlsx
   ```

   All ABC‑XYZ classifications, turnover figures, and charts recalculate automatically from the `silver` sheet.

3. **Lint (optional)**

   ```bash
   uv run ruff check .
   ```

---

## 📝 Notes & Limitations

- **Static pricing:** `unit_cost` is fixed per `part_id` — no OEM price escalation, rotable exchange, overhaul fees, or AOG expediting penalties are modelled.
- **Synthetic data:** demand and inventory are simulated; findings are illustrative of the *methodology*, not of a real airline's MRO economics.
- **Currency:** figures are presented in **Naira (₦)** to match the analysis workbook; adjust the multiplier band if you need a different denomination.
- **No seasonality adjustment:** turnover uses raw 12‑month scaling; a fuller treatment would apply STL/Prophet decomposition before computing CV.

---

## 📚 Data Attribution

This project uses third‑party data licensed under **CC BY 4.0**.

**Synthetic Aviation Spare Parts Demand, Inventory, and Stockout Dataset (2018–2026)**
- **Author:** Ghanshyam Ghatole
- **DOI:** [10.5281/zenodo.20551017](https://doi.org/10.5281/zenodo.20551017)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Modifications:** added a synthetic `unit_cost` column mapped deterministically to each `part_id` based on `part_class` and `ata_chapter`. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for full details.

---

## 📄 License

Project code and notebook released under the **MIT License** — see [`LICENSE`](LICENSE). The underlying dataset remains under **CC BY 4.0** and requires attribution.

---

## 🙏 Acknowledgements

- **ATA Spec 100** chapter taxonomy — the universal industry index for aircraft systems and components.
- The **ABC‑XYZ** segmentation framework, long used in airline MRO and OEM aftermarket planning to balance service levels against working‑capital efficiency.
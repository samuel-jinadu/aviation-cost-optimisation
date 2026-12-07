### 1. Dataset Overview
- **Rows:** 12,960 | **Columns:** 14
- **Duplicate Rows:** 0
- **Date Range (`period_start_date`):** 2018-01-01 to 2023-12-01 (72 unique periods)

### 2. Column Health & Cardinality
| Column             | Dtype          | Nulls    |   Unique | Values / Top 3                                                                      |
|:-------------------|:---------------|:---------|---------:|:------------------------------------------------------------------------------------|
| part_id            | str            | 0 (0.0%) |       60 | P001 (216), P002 (216), P003 (216) ...                                              |
| part_class         | str            | 0 (0.0%) |        3 | fast_moving, intermittent, slow_moving                                              |
| ata_chapter        | int64          | 0 (0.0%) |        6 | 21, 24, 27, 28, 32, 49                                                              |
| aircraft_type      | str            | 0 (0.0%) |        3 | A320, A321, B737                                                                    |
| location_id        | str            | 0 (0.0%) |        3 | BASE_HYD, LINE_DEL, MRO_BLR                                                         |
| period_start_date  | datetime64[us] | 0 (0.0%) |       72 | 2018-01-01 00:00:00 (180), 2018-02-01 00:00:00 (180), 2018-03-01 00:00:00 (180) ... |
| demand_quantity    | int64          | 0 (0.0%) |       27 | 0 (5192), 1 (1159), 2 (1006) ...                                                    |
| issues_quantity    | int64          | 0 (0.0%) |       24 | 0 (6289), 1 (1209), 2 (1020) ...                                                    |
| opening_inventory  | int64          | 0 (0.0%) |       35 | 15 (648), 16 (648), 32 (576) ...                                                    |
| closing_inventory  | int64          | 0 (0.0%) |       75 | 0 (1242), 10 (414), 16 (413) ...                                                    |
| stockout_indicator | int64          | 0 (0.0%) |        2 | 0, 1                                                                                |
| flight_cycles      | int64          | 0 (0.0%) |      672 | 429 (81), 428 (81), 674 (78) ...                                                    |
| lead_time_days     | int64          | 0 (0.0%) |        4 | 15, 30, 45, 60                                                                      |
| unit_cost          | float64        | 0 (0.0%) |       60 | 638.76 (216), 1426.71 (216), 940.46 (216) ...                                       |

### 3. Numeric Summary
|                   |   count |       mean |        std |   min |     50% |     max |
|:------------------|--------:|-----------:|-----------:|------:|--------:|--------:|
| demand_quantity   |   12960 |    3.39699 |    4.2106  |   0   |    2    |    27   |
| issues_quantity   |   12960 |    2.48426 |    3.5422  |   0   |    1    |    24   |
| opening_inventory |   12960 |   22.8056  |    9.76943 |   5   |   23    |    39   |
| closing_inventory |   12960 |   19.9028  |   14.0742  |   0   |   18    |    75   |
| flight_cycles     |   12960 |  694.141   |  173.174   | 383   |  698    |  1140   |
| lead_time_days    |   12960 |   37.2801  |   16.7272  |  15   |   30    |    60   |
| unit_cost         |   12960 | 8562.03    | 8655.69    | 172.3 | 6430.35 | 29248.2 |

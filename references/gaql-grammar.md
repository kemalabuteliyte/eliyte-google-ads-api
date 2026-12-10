# GAQL (Google Ads Query Language) Rules & Traps

## 1. Execution Method
* Always prefer **`GoogleAdsService.SearchStream`** for reporting (faster, no page tokens).
* Use **`GoogleAdsService.Search`** only when strict pagination (10,000 rows/page) is required.
* When unsure if a segment/metric/field combination is valid, query `GoogleAdsFieldService` first.

## 2. Critical GAQL Traps & Rules

### A. `segments.date` & Zero Impressions Trap
* Including `segments.date` (or most `segments.*` fields) in `SELECT` **automatically excludes zero-impression rows** (`ZERO_IMPRESSIONS`).
* If you need all active/paused campaigns regardless of whether they had impressions, omit `segments.date` from `SELECT` (you may still filter by `segments.date DURING LAST_30_DAYS` in `WHERE`).

### B. `WHERE` Clause Rules for `metrics.*`
* Any `metrics.*` field used in `WHERE` **must also be selectable** with the primary `FROM` resource.
* You cannot use `OR` in `WHERE` clauses. Use `IN (...)` or `CONTAINS ANY (...)` instead.
* String comparisons are case-sensitive unless using `LIKE` (case-insensitive) or `REGEXP_MATCH` with `(?i)`.

### C. Operators Reference
* **Standard:** `=`, `!=`, `>`, `>=`, `<`, `<=`, `IN (...)`, `NOT IN (...)`, `IS NULL`, `IS NOT NULL`
* **Pattern Matching:**
  * `LIKE '%keyword%'` / `NOT LIKE` (case-insensitive, `%` wildcard)
  * `REGEXP_MATCH 'pattern'` / `NOT REGEXP_MATCH` (uses **RE2 syntax**, full-string match—wrap with `.*` for substring matching)
* **Repeated Fields (Lists/Arrays):**
  * `CONTAINS ANY ('A', 'B')`
  * `CONTAINS ALL ('A', 'B')`
  * `CONTAINS NONE ('A', 'B')`
* **Date Ranges:**
  * `DURING TODAY | YESTERDAY | LAST_7_DAYS | LAST_14_DAYS | LAST_30_DAYS | THIS_MONTH | LAST_MONTH`
  * `BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'` (inclusive)

## 3. High-Value Views (v26.3)
* `campaign`, `ad_group`, `ad_group_ad`
* `keyword_view`, `search_term_view`
* `detail_placement_view`, `group_placement_view`
* `asset_group_product_group_view`, `shopping_performance_view`
* `per_store_view`, `partner_match_user_list_view`, `search_lift_keyword_bundle`
* `change_event` (requires `WHERE change_event.change_date_time` within last 30 days and `LIMIT <= 10000`)

## 4. Standard Performance Query Template
```sql
SELECT
  campaign.id,
  campaign.name,
  campaign.advertising_channel_type,
  campaign.status,
  metrics.impressions,
  metrics.clicks,
  metrics.cost_micros,
  metrics.conversions,
  metrics.conversions_value
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.status != 'REMOVED'
ORDER BY metrics.cost_micros DESC
```

# Data quality log

Raw rows: 340,249. Clean rows: 335,647 (340,249 − 3,702 duplicates − 900 test orders).

| # | Issue | How found | Rows affected | Fix | Before → after |
|---|---|---|---|---|---|
| 1 | City spelling variants (13 spellings, 4 cities) | `value_counts()` on `city` | all rows | Lowercase, trim, map to 4 names | 13 → 4 cities |
| 2 | Timestamps mixed UTC and IST (`legacy_pos` rows end in Z) | Sampled `created_at`; crosstab with `source_system` | **102,224** | Converted UTC to IST (+5:30) before deciding night | 0 → 0 UTC rows |
| 3 | Duplicate orders (same order from `app` and `legacy_pos`) | 3,702 repeated `order_id`; all identical apart from source | **3,702** | Kept the app row | 340,249 → 336,547 |
| 4 | Test orders (`is_test = True`) | `value_counts()` on `is_test` | 917 raw; **900** removed after dedupe | Removed | 336,547 → 335,647 |
| 5 | Refunds stored as separate negative rows (IDs end in `-R`) | Negative minimum GMV; status REFUNDED | 10,128 raw; 10,005 after cleaning | Kept separate, summed with delivered GMV for net GMV | All match a delivered order |
| 6 | Refund rows stamped exactly 6 hours after the original order | Compared refund time with original | 10,005 | Each refund takes the original order's time for night and launch flags | Without this, midnight-window refunds land in the wrong band |
| 7 | Cancelled orders | `status` | 8,793 raw; 8,661 after cleaning | Excluded from delivered analysis | |
| 8 | Blank `promo_code` | `isna().sum()` | 280,899 | Not an error (no promo used); left blank | |
| 9 | Blank `delivered_minutes` | `isna().sum()` | 18,921 | Equals cancelled + refunded rows; not imputed | |

**Reconciliation:** raw 321,328 delivered + 10,128 refunded + 8,793 cancelled = 340,249. After cleaning: 316,981 + 10,005 + 8,661 = 335,647.

**Validation checks run after cleaning:**
1. `order_id` is unique.
2. No unmapped cities.
3. 340,249 − 3,702 − 900 = 335,647.
4. Order `O0000129` (app and legacy copies) shows the same IST time (2026-08-03 07:09:24).
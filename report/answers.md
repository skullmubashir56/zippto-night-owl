# Zippto Night Owl: answers to the 12 business questions

**Definitions:** Night = orders placed 00:00–03:59 IST. Since launch = on or after 28 Sep 2026, 00:00 IST. Answers use cleaned, delivered orders unless stated. All timestamps converted to IST. Code runs in `notebooks/01_explore.ipynb`.

| # | Question | Answer | Notes and alternate readings |
|---|---|---|---|
| Q1 | Delivered orders after cleaning (16 weeks) | **316,981** | 335,647 clean rows = 316,981 delivered + 10,005 refund rows + 8,661 cancelled |
| Q2 | Net GMV by city since launch, ranked | **1. Bengaluru ₹3,21,23,771.74; 2. Mumbai ₹2,91,64,027.49; 3. Gurugram ₹1,70,17,372.66; 4. Hyderabad ₹1,68,15,852.52** | Net GMV = delivered GMV + refund rows (negative). Refund rows are stamped 6 hours after the original order, so each takes the original order's time. *Alternative (refund row's own timestamp): Bengaluru 3,21,19,888.75; Mumbai 2,91,61,024.59; Gurugram 1,70,13,914.02; Hyderabad 1,68,12,980.89. Not used.* |
| Q3 | Night share of orders since launch | **16.89%** | 29,343 of 173,726 delivered orders |
| Q4 | AOV (GMV), night vs day | **Day ₹575.30, Night ₹475.08** | Delivered orders since launch |
| Q5 | On-time %, night vs day | **Day 66.58%, Night 80.31%** | On time = delivered_minutes ≤ promised_minutes |
| Q6 | Contribution margin per order, night vs day | **Day ₹97.17, Night −₹21.52** | Net revenue = 22% × (GMV − discount) + delivery fee; minus rider cost by hour and ₹7 packaging. Night also carries the ₹20,60,800 store cost (16 stores × 56 nights × ₹2,300), including nights with no orders. *Alternative (before store cost): night ₹48.71.* |
| Q7 | City with most negative night margin per order | **Hyderabad (−₹52.14)** | Gurugram −₹50.65, Mumbai −₹9.41, Bengaluru −₹1.77 |
| Q8 | Night repeat rate | **85.72%** | Of 8,968 customers with a night order since launch, % with 2+ night orders. *Alternative (2+ orders of any kind): 97.97%.* |
| Q9 | Refund rate (refunded GMV ÷ GMV) | **Day 1.81%, Night 2.72%** | Since launch; refunds assigned to the original order's time |
| Q10 | Duplicate order rows removed | **3,702** | Same order from `app` and `legacy_pos`; app copy kept |
| Q11 | Raw rows with UTC timestamps | **102,224** | All `legacy_pos` rows, counted before conversion |
| Q12 | Experiment: night orders per assigned user | **Free delivery 0.7467 vs control 0.6501; lift +14.86%** | Denominator is every assigned user (42,000) including zero-order users; 95% CI of lift 10.3% to 19.4% |

---

## Setup (cleaning and flags)
```python
import pandas as pd, numpy as np, json
from pathlib import Path
from scipy import stats

base = Path(r"<path to data/raw>")
orders = pd.read_csv(base / "orders.csv")
raw = orders.copy()

# City names: 13 spellings -> 4 cities
city_map = {"bengaluru": "Bengaluru", "bangalore": "Bengaluru", "blr": "Bengaluru",
            "mumbai": "Mumbai", "bombay": "Mumbai",
            "gurugram": "Gurugram", "gurgaon": "Gurugram",
            "hyderabad": "Hyderabad", "hyd": "Hyderabad"}
orders["city_clean"] = orders["city"].str.strip().str.lower().map(city_map)

# Timestamps: legacy_pos rows are UTC (end with Z); convert to IST
is_utc = orders["source_system"] == "legacy_pos"
app_time = pd.to_datetime(orders.loc[~is_utc, "created_at"])
utc_time = (pd.to_datetime(orders.loc[is_utc, "created_at"], utc=True)
              .dt.tz_convert("Asia/Kolkata").dt.tz_localize(None))
orders["created_ist"] = pd.concat([app_time, utc_time])

# Remove duplicates (keep app row) and test orders
orders = orders.sort_values(["order_id", "source_system"])
orders = orders.drop_duplicates(subset="order_id", keep="first")
orders = orders[~orders["is_test"]]

# Refund rows (IDs end in -R, stamped +6h) take the original order's time
orders["base_id"] = orders["order_id"].str.replace(r"-R$", "", regex=True)
orig_time = orders[orders["status"] != "REFUNDED"].set_index("order_id")["created_ist"]
orders["order_ts"] = orders["base_id"].map(orig_time)

# Flags
orders["hour"] = orders["order_ts"].dt.hour
orders["is_night"] = orders["hour"] < 4
orders["since_launch"] = orders["order_ts"] >= pd.Timestamp("2026-09-28")
d = orders[orders["status"] == "DELIVERED"]
since = d[d["since_launch"]]
```

## Q1
```python
len(orders[orders["status"] == "DELIVERED"])   # 316,981
```

## Q2
```python
s = orders[orders["since_launch"] & orders["status"].isin(["DELIVERED", "REFUNDED"])]
s.groupby("city_clean")["gmv"].sum().sort_values(ascending=False).round(2)
```

## Q3
```python
print(len(since), round(100 * since["is_night"].mean(), 2))   # 173,726  16.89
```

## Q4
```python
since.groupby("is_night")["gmv"].mean().round(2)
```

## Q5
```python
since = since.copy()
since["on_time"] = since["delivered_minutes"] <= since["promised_minutes"]
(since.groupby("is_night")["on_time"].mean() * 100).round(2)
```

## Q6 and Q7
```python
rider = pd.read_csv(base / "cost_rider_by_hour.csv")
with open(base / "cost_sheet.json") as f:
    cost_sheet = json.load(f)
stores = pd.read_csv(base / "stores.csv")

m = since.merge(rider, on="hour", how="left")
m["net_rev"] = cost_sheet["gross_margin_on_goods"] * (m["gmv"] - m["discount"]) + m["delivery_fee"]
m["margin_pre_store"] = m["net_rev"] - m["rider_cost_per_order"] - cost_sheet["packaging_cost_per_order"]

first_day = pd.Timestamp("2026-09-28")
last_day = orders["order_ts"].dt.normalize().max()
n_nights = (last_day - first_day).days + 1                  # 56
n_night_stores = int(stores["night_enabled"].sum())         # 16
total_store_cost = n_night_stores * n_nights * cost_sheet["night_store_cost_per_store_per_night_inr"]  # 2,060,800

night = m["is_night"]
day_margin = m.loc[~night, "margin_pre_store"].mean()                                   # 97.17
night_margin = (m.loc[night, "margin_pre_store"].sum() - total_store_cost) / night.sum()  # -21.52

# Q7: by city
stores["city_clean"] = stores["city"].str.strip().str.lower().map(city_map)
stores_per_city = stores[stores["night_enabled"]].groupby("city_clean").size()
store_cost_city = stores_per_city * n_nights * cost_sheet["night_store_cost_per_store_per_night_inr"]
g = m[night].groupby("city_clean")
((g["margin_pre_store"].sum() - store_cost_city) / g.size()).sort_values().round(2)
```

## Q8
```python
night_orders_per_customer = since[since["is_night"]].groupby("customer_id").size()
print(len(night_orders_per_customer), round(100 * (night_orders_per_customer >= 2).mean(), 2))   # 8,968  85.72
```

## Q9
```python
refund_rows = orders[(orders["status"] == "REFUNDED") & orders["since_launch"]]
refunded_gmv = refund_rows.groupby("is_night")["gmv"].sum().abs()
gmv = since.groupby("is_night")["gmv"].sum()
(100 * refunded_gmv / gmv).round(2)
```

## Q10 and Q11
```python
# Q10: from the cleaning step
print(len(raw) - len(raw.drop_duplicates(subset="order_id")))      # 3,702 (counted on raw)
# Q11: counted on raw data before conversion
raw["created_at"].astype(str).str.endswith("Z").sum()               # 102,224
```

## Q12
```python
exp = pd.read_csv(base / "experiment_assignment.csv")
night_counts = since[since["is_night"]].groupby("customer_id").size()
exp["night_orders"] = exp["customer_id"].map(night_counts).fillna(0)

q12 = exp.groupby("experiment_group")["night_orders"].agg(users="count", night_orders="sum", per_user="mean")
lift = 100 * (q12.loc["free_delivery", "per_user"] / q12.loc["control", "per_user"] - 1)   # +14.86
```

---
## Bonus 1: do night users order more during the day?
```python
cust = exp[["customer_id", "experiment_group"]].copy()
cust["day_since"] = cust["customer_id"].map(since[~since["is_night"]].groupby("customer_id").size()).fillna(0)
cust["night_since"] = cust["customer_id"].map(since[since["is_night"]].groupby("customer_id").size()).fillna(0)
cust["pre"] = cust["customer_id"].map(d[~d["since_launch"]].groupby("customer_id").size()).fillna(0)
cust["night_user"] = cust["night_since"] > 0
cust["night_user_int"] = cust["night_user"].astype(int)

import statsmodels.formula.api as smf
model = smf.ols("day_since ~ night_user_int + pre", data=cust).fit()
```
Result: −0.033 extra day orders for night users (95% CI −0.088 to +0.022, p = 0.241). No difference we can detect.

## Bonus 2: 4-week night demand forecast
```python
wk = since[since["is_night"]].copy()
wk["week"] = ((wk["order_ts"].dt.normalize() - pd.Timestamp("2026-09-28")).dt.days // 7) + 1
series = wk.groupby("week").size()
slope, intercept = np.polyfit(series.index, series.values, 1)
future = np.arange(9, 13)
trend = (slope * future + intercept).round(0)
flat = np.full(4, round(series.iloc[-3:].mean()))
```
Result: actual weeks 1–8 = 3946, 3766, 3791, 3560, 3538, 3637, 3567, 3538; flat 3,581 a week; trend 3,436 to 3,281.
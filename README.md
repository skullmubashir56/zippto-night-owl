# Zippto Night Owl: are late-night orders making or losing money?

India AI Open, Round 2. Data Analyst (Gen AI), Build level. Solo project.

## Answer
Night orders lose money as they run today, and free delivery made that worse. A night order earns ₹48.71 before store cost but **−₹21.52 after it** (a day order earns ₹97.17). Free delivery lifted night orders 14.9% but cut night margin by ₹12.48 per user, and the lift is fading.

## Links
- Dashboard: https://public.tableau.com/app/profile/mubashir.shaikh/viz/ZipptoNightOwlnighteconomics/Dashboard1
- Report and CFO memo: https://docs.google.com/document/d/1t1dS-dXKIRCstHSUlleE2EHbEZ6sQGad5QHT9NJnk_o/edit?usp=sharing
- Answers to the 12 questions, with code: [report/answers.md](report/answers.md)
- Data quality log: [report/data_quality_log.md](report/data_quality_log.md)

## Repo map
- `notebooks/`: the analysis notebook (`01_explore.ipynb`): cleaning, the 12 questions, unit economics, experiment, dashboard export
- `report/`: answers, data quality log, charts (`bridge.png`, `novelty.png`), margin table by band and city, PDF of the report
- `dashboard/`: small export files used by the dashboard (`experiment_weekly.csv`, `bridge.csv`)
- `requirements.txt`: Python packages
- 'report\forecast.png' : forecast chart

## How to rerun
1. Download the dataset from the link in the brief and unzip it into `data/raw/` (not committed).
2. `pip install -r requirements.txt`
3. Open the notebook in `notebooks/`, set `base` to your `data/raw` path, and Run All.

## Method
1. **Clean:** map 13 city spellings to 4; convert UTC (`legacy_pos`) timestamps to IST; remove 3,702 duplicate orders and 900 test orders; give each refund row its original order's time.
2. **Margin:** net revenue = 22% × (GMV − discount) + delivery fee, minus rider cost by hour, ₹7 packaging and the ₹2,300 night store cost per store per night (including nights with no orders).
3. **Experiment:** randomisation checks, night orders per assigned user, 95% confidence intervals, a weekly novelty check and margin per user.
4. **Bonus:** whether night users also order more by day (no difference we can detect), and a 4-week night demand forecast (`report/forecast.png`).

## Key assumptions
- Night = 00:00–03:59 IST. Since launch = on or after 28 Sep 2026.
- Margin uses delivered orders and excludes refunds.
- Store cost is spread across each store's night orders.

## Tools
Python (pandas, scipy), Tableau Public and Google Docs. Built with AI assistance (Claude); I ran and checked each step.
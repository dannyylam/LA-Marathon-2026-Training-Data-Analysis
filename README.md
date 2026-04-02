# LA Marathon 2026 — Training Data Analysis

**Tools:** Python · Pandas · Plotly · Tableau Public  
**Data:** Personal Strava export (459 runs · 3,700+ miles · Aug 2021 – Apr 2026)  
**Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/danny.lam1752/viz/LAMarathon2026TrainingAnalysisDannyLam/DannyLam)

---

## Overview

I started running in 2024 during one of the harder periods of my life.
I needed something — anything — to hold onto, and running became that thing.

I hated it at first. But I showed up the next week anyway. And the week after that.
Slowly, without noticing, I hated it less. Then I started loving it.

I ran my first half marathon in April 2025. Then on March 8, 2026,
I crossed the finish line at the LA Marathon in 3:16 — a debut I never
thought I'd attempt, from someone who never thought they'd be a runner.

This project analyzes the data behind that journey. But the real finding
isn't in the charts — it's that the goal was never really the marathon.
It was the person I became in the process of training for it.

---

## Questions This Analysis Answers

- How did my monthly mileage build from July 2024 to race day?
- Did my pace actually improve over time — and by how much?
- How did my aerobic efficiency change? (Same heart rate, faster pace?)
- What did my long run progression look like leading into race day?

---

## Dataset

Raw export from Strava (`activities.csv`) containing 1,125 total activities.  
Filtered to 459 runs after removing cycling, strength, and other activity types.

**Key fields used:**
- `Distance` — converted from km to miles
- `Moving Time` — used to calculate pace (min/mile)
- `Average Heart Rate` — used for aerobic efficiency analysis
- `Activity Date` — used for time-series grouping

---

## Methodology

**ETL Pipeline (Python + Pandas):**
1. Loaded raw Strava export and filtered to runs only
2. Converted distance from kilometers to miles
3. Calculated pace (min/mile) from moving time and distance
4. Removed data quality outliers (pace < 3 or > 20 min/mile)
5. Engineered features: training phase, long run flag, time period groupings
6. Aggregated into monthly, weekly, and quarterly summary tables
7. Exported clean CSVs for Tableau visualization

**Training phases defined:**
| Phase | Period |
|-------|--------|
| Pre-Training | Before Jul 2024 |
| Base Building | Jul – Dec 2024 |
| Building Peak | Jan – Jun 2025 |
| Peak Training | Jul – Dec 2025 |
| Marathon Block | Jan – Mar 2026 |

---

## Key Findings

**Mileage:** Went from ~27 miles in July 2024 to a peak of 262 miles in February 2026  
**Pace:** Improved from 11:00 min/mile median in Q1 2024 to 8:32 by Q4 2025  
**Efficiency:** Average heart rate dropped from 156 bpm to 139 bpm while pace improved — classic aerobic adaptation  
**Long Runs:** Completed 155 runs of 10+ miles, including multiple 20+ mile training runs

---

## Files

| File | Description |
|------|-------------|
| `strava_analysis.ipynb` | Full analysis notebook |
| `data/activities.csv` | Raw Strava export |
| `output/runs_clean.csv` | Cleaned run data (one row per run) |
| `output/monthly_summary.csv` | Monthly aggregated stats |
| `output/quarterly_summary.csv` | Quarterly pace progression |
| `output/hr_pace_analysis.csv` | Heart rate vs pace data |

---

## Dashboard

Built in Tableau Public — four views telling one story:

1. **Monthly Mileage Build** — bar chart showing training volume ramp
2. **Pace Progression** — quarterly line chart showing speed improvement
3. **Long Run Tracker** — scatter plot of every 10+ mile run
4. **HR vs Pace** — aerobic efficiency scatter colored by training phase

[View Live Dashboard](https://public.tableau.com/app/profile/danny.lam1752/viz/LAMarathon2026TrainingAnalysisDannyLam/DannyLam)

---

*Built by Danny Lam — data analyst based in Baldwin Park, CA*

# ERCOT Load Analysis
**Texas Power Demand Forecasting & Anomaly Detection**

---

## Why I built this

I wanted to understand how anomaly detection actually works in practice —
not as a textbook exercise, but in a domain where the output influences
real operational decisions.

Energy demand data felt like the right place to start.
The consequences of missing an anomaly are concrete:
blackouts, grid failures, financial loss.
That made the problem worth taking seriously.

---

## What I found

The most unexpected insight came from comparing two simple statistics.

From 2022 to 2024, ERCOT's **peak demand** barely moved (+0.1% in 2024),
while **median demand** rose steadily every year.
At first glance, that looks like a stable grid.
It isn't.

Peak is determined by weather extremes — how hot the summer gets.
Median reflects what the grid carries on an ordinary day.
When median rises while peak holds flat, it means the baseline
load is growing structurally: data centers, industrial facilities,
infrastructure that runs 24 hours regardless of temperature.
The grid is getting heavier at its floor, not just its ceiling.

That distinction — between weather-driven peaks and structural baseline growth —
isn't visible if you only look at one number.

---

## The limit I ran into

Winter Storm Uri (February 2021) is the most consequential grid event
in recent Texas history. I expected anomaly detection to catch it clearly.

It caught Phase 1 — the demand surge as temperatures collapsed and
heating load overwhelmed the grid. That showed up as a +60% deviation
from the contextual baseline.

Phase 2 was different. When ERCOT initiated forced rolling blackouts,
recorded demand dropped — not because people stopped needing power,
but because supply was cut. To a demand-only model, that looks like
a quiet winter night.

This isn't a flaw in the model. It's a data boundary.
Detecting supply-side failures requires supply-side data:
generation capacity, frequency deviation, emergency event logs.
A model that doesn't know this boundary is more dangerous
than one that does.

---

## Structure

01_data_collection.ipynb  — EIA API data pipeline (2019–2024)

02_eda.ipynb              — Demand patterns, seasonal structure, Uri in context

03_anomaly_detection.ipynb — Contextual Baseline + Isolation Forest comparison

## Data Source

U.S. Energy Information Administration (EIA) Open Data API
— ERCOT (ERCO) hourly demand, 2019–2024
— 52,608 hourly observations

## Stack

Python · pandas · matplotlib · scikit-learn · EIA API

---
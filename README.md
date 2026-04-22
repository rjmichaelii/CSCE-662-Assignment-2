# CSCE 662 Assignment 2: Olympic Athlete Profile Mining

This repository contains a reproducible notebook-based data mining submission
using `data/raw/athlete_events.csv`, the historical Olympic athlete-event
dataset.

## Problem

The assignment is open-ended, so this project frames the problem as a sports
resource-deployment task: when training, health, and scouting resources are
limited, which Olympic athlete-event profiles have historically shown unusually
high medal outcomes?

The goal is not to make causal claims or exclude athletes. The goal is to mine
interpretable historical patterns that could help an analyst decide where to
invest closer human review.

## Project Structure

```text
.
├── data/
│   ├── cleaned/
│   │   └── athlete_events_cleaned.csv
│   └── raw/
│       └── athlete_events.csv
├── notebooks/
│   ├── 01_datacleaning_and_eda.ipynb
│   ├── 02_modeling.ipynb
│   └── 03_results_and_visuals.ipynb
├── results/
│   ├── eda/
│   │   └── sport_summary.csv
│   ├── modeling/
│   │   ├── model_stats.csv
│   │   └── profile_rules.csv
│   └── report.md
├── README.md
└── requirements.txt
```

## Deployment Architecture

The notebook workflow:

1. Loads `data/raw/athlete_events.csv`.
2. Cleans `NA` values and converts age, height, weight, year, and medal fields.
3. Engineers readable profile features such as sport, sex, season, era, age
   band, height band, weight band, and BMI band.
4. Mines one-, two-, and three-feature profiles associated with medal outcomes.
5. Filters low-support profiles.
6. Tests above-baseline medal rates and applies Benjamini-Hochberg
   false-discovery-rate correction to reduce the risk of false discoveries.
7. Exports tables and a written report that an analyst could use as a triage
   layer before making any coaching, scouting, or resource-allocation decision.

## Run

Run the notebooks in order:

1. `notebooks/01_datacleaning_and_eda.ipynb`
2. `notebooks/02_modeling.ipynb`
3. `notebooks/03_results_and_visuals.ipynb`

The analysis code uses only the Python standard library. Jupyter is needed only
to open and execute the notebooks interactively.

## Outputs

- `data/cleaned/athlete_events_cleaned.csv`: cleaned dataset produced by the
  first notebook.
- `results/report.md`: concise assignment report with motivation, architecture,
  results, interpretation, and ethics notes.
- `results/modeling/profile_rules.csv`: ranked profile rules with support,
  medal count, medal rate, lift, p-value, and q-value.
- `results/modeling/model_stats.csv`: run-level metrics used by the report.
- `results/eda/sport_summary.csv`: sport-level participation and medal-rate
  summary.

## Current Result Snapshot

On the included dataset, the notebooks analyze 271,116 athlete-event starts. The
global medal rate is 14.67%, and the mined rules identify statistically
significant above-baseline profiles after false-discovery-rate correction.

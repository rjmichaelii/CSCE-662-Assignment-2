# Assignment 2: Olympic Athlete Profile Mining

## Motivation

A practical post-crisis sports-development problem is deciding where limited training, health, and scouting resources should go. Historical Olympic data can help identify athlete-event profiles that are consistently associated with medal outcomes, while also showing where apparent patterns may be too weak to trust.

## Data Source

The analysis uses `data/raw/athlete_events.csv`, containing 271,116 athlete-event starts from 135,571 athletes, 66 sports, and Olympic Games from 1896 through 2016.

Important data-quality limits:

- Missing age values: 9,474
- Missing height values: 60,171
- Missing weight values: 62,875
- Medal outcomes are recorded per athlete-event row, so team medals appear once per athlete.

## Deployment Architecture

The proposed deployment is a notebook-based data mining workflow. It is designed for an analyst who needs reproducible evidence before deciding where to invest closer human review.

1. `notebooks/01_datacleaning_and_eda.ipynb` loads the raw CSV, normalizes missing values, creates `data/cleaned/athlete_events_cleaned.csv`, and exports the sport summary.
2. `notebooks/02_modeling.ipynb` engineers interpretable profile features and mines above-baseline medal profiles with false-discovery-rate correction.
3. `notebooks/03_results_and_visuals.ipynb` reads the exported tables and builds this report.
4. The exported profile rules can be used as a triage layer for coaches, analysts, or sports ministries, but final decisions should include domain knowledge, fairness constraints, athlete health, and current access to facilities.

## Results

The global medal rate is 14.67%. After support filtering, 2,790 above-baseline profiles were statistically tested; 2,210 remained significant at q <= 0.05.

| Rank | Profile | Starts | Medals | Medal Rate | Lift | q-value |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Age=35+; Era=early; Sport=Sailing | 307 | 178 | 57.98% | 3.95 | 5.57e-100 |
| 2 | Era=early; Sport=Archery | 265 | 137 | 51.70% | 3.52 | 1.22e-63 |
| 3 | Era=early; Sport=Hockey | 463 | 222 | 47.95% | 3.27 | 2.5e-89 |
| 4 | Era=early; Sport=Sailing | 980 | 465 | 47.45% | 3.23 | 2.69e-182 |
| 5 | Era=early; Sex=M; Sport=Sailing | 969 | 459 | 47.37% | 3.23 | 2.04e-179 |
| 6 | Era=cold-war; Sex=F; Sport=Basketball | 308 | 143 | 46.43% | 3.16 | 1.16e-54 |
| 7 | Era=cold-war; Sex=F; Sport=Handball | 357 | 165 | 46.22% | 3.15 | 2.37e-62 |
| 8 | Era=cold-war; Sex=F; Sport=Hockey | 311 | 143 | 45.98% | 3.13 | 1.13e-53 |
| 9 | Age=20-24; Era=early; Sport=Rowing | 609 | 277 | 45.48% | 3.10 | 1.34e-100 |
| 10 | Sex=F; Sport=Rowing; Weight=75-89kg | 736 | 326 | 44.29% | 3.02 | 3.23e-112 |

## Interpretation

The strongest profiles are not universal prescriptions for every athlete. They are evidence-backed segments where medal outcomes were historically more common than the dataset baseline. The deployment value is that a coach, analyst, or sports ministry could use these profiles as a triage layer, then combine the result with domain knowledge, current athlete health, access to facilities, and fairness constraints.

## Ethical and Validity Notes

- The analysis is descriptive, not causal; it should not be used to exclude athletes from opportunities.
- Historical Olympic access was unequal across nations, genders, and eras, so deployment should account for structural bias.
- Anthropometric fields are incomplete, especially in older records.
- The false-discovery control reduces multiple-testing risk, but it does not remove all sampling bias.

## Reproduction

Run the notebooks in order from the repository root or from JupyterLab:

1. `notebooks/01_datacleaning_and_eda.ipynb`
2. `notebooks/02_modeling.ipynb`
3. `notebooks/03_results_and_visuals.ipynb`

Outputs:

- `data/cleaned/athlete_events_cleaned.csv`: cleaned dataset used by the mining notebook.
- `results/modeling/profile_rules.csv`: ranked statistically tested athlete profiles.
- `results/eda/sport_summary.csv`: sport-level participation and medal-rate summary.
- `results/report.md`: generated report.

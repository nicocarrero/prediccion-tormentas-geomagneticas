# Geomagnetic Storm Prediction with NASA Data

[Leer en español](README.md)

Which solar eruptions cause geomagnetic storms? This project builds a classification model that prioritizes which coronal mass ejections (CMEs) to review first, using public data from NASA's DONKI API. It walks through the six CRISP-DM phases, from building the dataset to a published dashboard.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicocarrero/prediccion-tormentas-geomagneticas/blob/main/prediccion_tormentas_geomagneticas.ipynb)
[![Dashboard](https://img.shields.io/badge/Dashboard-live-ff7a1a)](https://tormentassolares.netlify.app)

![Dashboard: landing page](docs/01_dashboard_portada.png)

*The notebook, the dashboard and the written analysis are in Spanish.*

## Result

On the test set (the 1,990 most recent CMEs, which the model never saw nor used to choose the model or the threshold):

| | Result |
|---|---|
| Storms detected | **27 of 28 (96%)** |
| CMEs to review | **7.3%** (145 of 1,990) |
| Improvement over random picking | **13.2×** (precision 0.186 vs. 0.014) |
| Success goal | recall ≥ 85% with alerts ≤ 15% of CMEs: **met** |

The model does not aim to get every case right but to **shrink the analyst's search space**: it flags the ~7% of CMEs to look at first. Precision is low by design (storms are 1.4% of CMEs, so detecting almost all of them means accepting false alarms), and recall was prioritized because missing a storm costs more than a false alarm.

![Model vs. random](docs/06_modelo_vs_azar.png)

## The dataset did not exist: it was built

There is no ready-made table to model. It was assembled by joining two endpoints of the public [DONKI](https://ccmc.gsfc.nasa.gov/DONKI/api/) API:

- `/CME`: each ejection (date, speed, width, origin on the Sun).
- `/GST`: each geomagnetic storm (Kp index and the CMEs that caused it).

The period is 2012–2026, covering solar cycles 24 and 25. The target variable is `tormenta` (1 if the CME caused a storm with Kp ≥ 5). Of the 188 recorded storms, 92 have no linked CME (for example, those caused by fast solar wind), so they produce no positive cases.

## How data leakage was avoided

- **Date-based split** (60% train, 20% validation, 20% test), not random: the model predicts future CMEs, and a random split would show it near-identical events during training.
- **EDA, tuning and normalization using train only.**
- Endpoints describing events after the CME were discarded, along with `kp_max` (it is the storm's outcome).
- Hyperparameters were tuned with `TimeSeriesSplit`, so each fold trains on the past and validates on the future.

## Models and decision

Logistic regression, Random Forest and Gradient Boosting were compared, tuned with `RandomizedSearchCV`. To compare them fairly, each model's threshold is the highest one that keeps recall ≥ 85% on validation. With only 26 storms in validation, differences between models fell within the noise, so a **parsimony rule** was applied: logistic regression is chosen unless another model cuts alerts by 3 points or more.

The decision was confirmed on test:

| Model | Validation recall | Test recall | CMEs flagged |
|---|:---:|:---:|:---:|
| **Logistic regression** | 0.885 | **0.964** | 7.3% |
| Random Forest | 0.885 | 0.821 | 4.7% |
| Gradient Boosting | 0.885 | 0.750 | 4.4% |

The tree-based models have slightly higher precision but do not hold their recall on new data.

## What makes a CME dangerous

According to permutation importance, what matters most is **where it points** (`ang_dist_tierra`) and **how wide it is** (`angulo`). Speed adds little once direction is known, because they share information. This matches the exploratory analysis: a fast CME that does not point at Earth does not cause a storm.

![Feature importance](docs/07_importancia_variables.png)

## Dashboard

The deliverable is a static web dashboard, [tormentassolares.netlify.app](https://tormentassolares.netlify.app), to explore the test set: an analyst desk with each CME's risk score, a threshold simulator and a chart gallery. Scores were computed in the notebook and are embedded in the page.

![Dashboard: analyst desk](docs/02_dashboard_mesa_analista.png)

## Limitations

- **The magnetic field (Bz) is missing.** It is a key variable but is only measured 30 to 60 minutes before impact. Without it, fast, head-on but harmless CMEs cannot be told apart from dangerous ones, and false alarms are unavoidable with this data.
- **Few storms in validation and test (26 and 28).** Metrics are volatile: a single storm moves recall by about 4 points. Small differences between models should not be over-interpreted.
- **Reliance on human records.** Labels come from manual analyses, and for the 4% of CMEs without a single analysis flagged as the most accurate, the first available one was used.
- **Uncalibrated probabilities.** `class_weight` distorts the real probability, so the score ranks CMEs but is not a probability.
- **The `loc_conocida` variable.** It is the second most important: it indicates whether the catalog records the CME's origin location. It could reflect how events are cataloged rather than a physical effect, so it should be reviewed before real-world use.

It is an exploratory tool that complements, but does not replace, official forecasts.

## Maintenance plan (for real use)

Serve the model through an API or in batches to score new CMEs, log scores and alerts, recompute recall whenever a storm is confirmed, and retrain if it drops below 85% or if variable behavior shifts with the solar cycle. Details are in Phase 6 of the notebook.

## How to run

1. Open the notebook in Colab with the badge above.
2. Run the cells in order. DONKI API data is read from the [`donki-data`](https://github.com/nicocarrero/donki-data) repository, so no key or account is needed.

## Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Google Colab · CRISP-DM methodology · static HTML dashboard (Netlify)

## Data source

NASA, Community Coordinated Modeling Center (CCMC). *DONKI: Space Weather Database Of Notifications, Knowledge, Information*, public API.

# AirportCongestionPredictor
Advanced Machine Learning course project.

Most delay research asks whether one flight will be late. We ask a different question: will the *airport* become congested in the next one to three hours? When an airport gets busy, delays spread through late aircraft and crowded schedules to other flights and other airports, so an early warning gives airlines time to move resources before a disruption grows.

For each airport and forecast time, our models output three separate probabilities: the chance that the hour starting 1, 2 and 3 hours from now is congested.

## Key results

Held-out test, January to August 2026. Metric: average precision (AP), scored on identical rows within each horizon (rows with a valid outcome and a prediction from all eight models). A random guess scores about 0.35, because 35% of test hours were congested.

| Model | +1h | +2h | +3h |
|---|---|---|---|
| Persistence | 0.577 | 0.564 | 0.561 |
| Historical rate | 0.634 | 0.636 | 0.639 |
| Logistic regression | 0.832 | 0.811 | 0.800 |
| XGBoost | 0.845 | 0.828 | 0.819 |
| Local transformer | 0.851 | 0.837 | 0.828 |
| Network transformer | 0.851 | 0.837 | 0.827 |
| Tuned wider transformer | 0.852 | 0.837 | 0.828 |
| Three-model MLP average | 0.854 | 0.840 | 0.830 |
| *Common test targets* | *111,428* | *104,308* | *97,373* |

- Models that use recent conditions and the schedule gain about 0.2 AP over the simple baselines.
- XGBoost is the strongest baseline at every horizon. The temporal models add a small further gain, and the three-model MLP average ranks highest.
- Upstream (network) features showed no clear lift: the network minus local transformer difference was about 0.000 AP (95% interval −0.001 to +0.001).
- At +1h, XGBoost scores F1 0.752 and Brier error 0.129 with 8.4 alerts per airport per day. The MLP average scores F1 0.760 and Brier 0.125 with 7.8 alerts. Alert cutoffs were chosen on different validation windows.

## Problem definition

| Term | Definition |
|---|---|
| Unit of prediction | One airport and one target hour |
| Forecast issue time | Hourly, in UTC |
| Horizons | +1h, +2h, +3h, scored as three separate one-hour outcomes (for a forecast at 10:00: 11–12, 12–13, 13–14) |
| Inputs | The previous 24 completed hours, plus schedule information treated as known at issue time |
| Congested hour | At least 30% of eligible departures delayed 15+ minutes, with at least 5 eligible departures |
| Eligible departure | Non-cancelled, with a valid departure-delay outcome. Flights are assigned to hours by scheduled departure time |
| Unscorable hour | Fewer than 5 eligible departures (about 28% of airport-hours, mostly overnight). These are excluded, not treated as calm |

**Chronological split** (the split follows the target hour, with no shuffling of neighboring hours):

| Split | Period | Purpose |
|---|---|---|
| Train | Jan 2023 to Dec 2024 | Fit models and preprocessing |
| Validation | Jan to Dec 2025 | Tune settings, choose alert cutoffs |
| Test | Jan to Aug 2026 | Final comparison, used once on frozen models |

Congested hours were 26% of train, 28% of validation and 35% of test, so AP should be compared across models on the same rows, not across periods.

## Data

- **Source:** U.S. Bureau of Transportation Statistics (BTS) Reporting Carrier On-Time Performance, all U.S. domestic flights reported, Jan 2023 to Aug 2026 (about 25.7M flights, about 964k airport-hours for the 30 selected airports).
- **Airports:** the top 30 by scheduled departure volume in the training period. Flights connecting to the wider network are kept for the upstream calculations.
- **Not included in this repository:** the raw and processed data are large. [Describe where to get them, e.g. download instructions or shared drive.]
- Timestamps are stored in UTC. Airport IDs are strings.

## Approach

1. **Data preparation (Part 1):** clean monthly BTS files, build airport-hour features and independent labels, and assign chronological splits.
2. **Network features (Part 2):** for each destination, forecast time and horizon, combine the flights scheduled to arrive in the target hour with the recent delayed-departure rate at their origin airports. The transparent score is *exposure = scheduled incoming flights × recent origin delay rate*, using the previous three hours of departures. It is an exposure index, not a causal estimate, and missing origin data stays missing instead of becoming zero. Eleven aggregated features are passed to the models.
3. **Baselines and XGBoost (Part 3):**
   - *Persistence:* was the last completed hour congested?
   - *Historical rate:* training-period congestion rate for this airport at this local day and hour.
   - *Logistic regression:* lags, rolling summaries, delays, backlog and schedule features.
   - *XGBoost:* the same inputs with nonlinear interactions.
   - Each learned model has a local and a local plus network variant, with one fitted model per horizon. Settings and alert thresholds are chosen on validation only.
4. **Temporal models (Part 4):** local and network transformers over the 24-hour history, a wider tuned transformer, and a three-model MLP average of flattened-history models trained with different seeds.
5. **Evaluation and dashboard (Part 5):** one shared metrics pipeline (average precision, precision, recall, F1, Brier error, alerts per airport per day) and an interactive dashboard with a national risk map, selected-airport detail and upstream exposure routes.

All features use only information available at forecast time. A flight still in the air never contributes its final delay.

## Repository layout

- Run the walkthrough notebooks in `notebooks/` for each part. Loading the saved artifacts does not download data or retrain models.
- Part 3 (baselines and XGBoost): the notebook trains only if saved validation predictions do not exist. Set `REBUILD = True` to force a retrain. Set `GENERATE_TEST = True` only after settings and thresholds are frozen, because test rows are never used for fitting, tuning or thresholds.
- [Add the command to launch the dashboard, e.g. `streamlit run app/<file>.py`.]

Every model package is meant to be reloadable without retraining: it contains the fitted model, preprocessing, ordered feature schema, metadata, validation-selected thresholds and a small smoke test that reproduces its predictions.

## Limitations

- **Retrospective data:** BTS does not record when cancellations were announced or schedules were finalized. We assume schedules were known in advance.
- **Delay rate is a proxy:** it measures late departures, not runway or gate queues. The models flag risk; they do not explain its cause.
- **Conditions shift:** 2026 was more congested than 2025, so alert cutoffs tuned on validation may fire too rarely in live use.
- **Network signal is narrow:** upstream features covered 30 airports and one exposure measure, and showed no clear lift in this setup. This does not show that networks don't matter.
- **Not yet a live system:** the results are a strong candidate for a prospective pilot that tests a shared alert budget, not a deployed tool.
- Weather data is not used.

## Team

| Name | Part |
|---|---|
| Jessica North | Part 1: data preparation and target construction |
| Julia Fang | Part 2: network features |
| Samantha Feinberg | Part 3: baselines and XGBoost |
| Daksh Prajapati | Part 4: temporal models |
| Jeevanram Srinivasan | Part 5: evaluation and dashboard [confirm] |

## Data source

U.S. Bureau of Transportation Statistics. *Reporting Carrier On-Time Performance.* https://www.transtats.bts.gov/

## License

[Add a license, or state "For academic use."]

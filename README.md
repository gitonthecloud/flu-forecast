# Time Series Analysis and Forecasting: Flu Doctor Visits

Analysis of weekly flu data and forecasting of flu visits to the doctor using lag features and Google search-term data as leading indicators.

> **Scope:** This is a learning project based on this [tutorial](https://www.kaggle.com/ryanholbrook/time-series-as-features).

## Overview

The project asks two questions:

1. How well can flu visits be forecast from their own recent history (lag features)?
2. Does adding lagged flu-related Google search terms improve the forecast?

## Data

This project uses the Flu Trends data of the TS Course Data dataset from Kaggle.

The dataset is not included in this repository.
Please login to Kaggle and download it from:

https://www.kaggle.com/datasets/ryanholbrook/ts-course-data/flu-trends.csv

All rights and licensing remain with the original publisher.

- **File:** `flu-trends.csv`
- **Size:** 366 weekly observations, from 2009-06-29 to 2016-07-03
- **Target:** `FluVisits`, the number of flu-related doctor visits
- **Other columns:** weekly Google search-term indicators, including `FluCough`, `FluFever`, `InfluenzaA` and `IHaveTheFlu`
- Each row covers one week, so the `Week` column is converted to a weekly `PeriodIndex`.

## Approach

1. **Exploratory analysis.** The series peaks irregularly around the turn of each year, in timing and magnitude. This looks more like cyclic behaviour (serial dependence) than a fixed trend or seasonal pattern.
2. **Choosing lags.** Lag plots show a linear relationship between flu visits and their past values. The partial autocorrelation plot shows significant correlation at lags 1 to 4.
3. **Model 1: lags of flu visits.** Linear Regression on lags 1 to 4, tested on the final 60 weeks (chronological split, no shuffling).
4. **Model 2: adding leading indicators.** The same model plus three lags of each of the four search-term series, because search activity rises before doctor visits.
5. **Eight-week forecast.** A multi-output Linear Regression predicts the next 8 weeks of visits from lags 1 to 4, using a 75/25 chronological split (269 training weeks, 90 test weeks).

## Results

- Adding search-term lags (Model 2) lets the forecast anticipate the rises and falls in visits better than lags of flu visits alone. This comparison is made visually in the notebook; [add RMSE for both models].
- The eight-week multi-output model scores:

| Dataset | RMSE (visits) |
|---------|---------------|
| Train   | 389.12        |
| Test    | 582.33        |

![Flu Visits](images/flu_visits.jpg)

![Flu Visits Periodogram](images/flu_visits_periodogram.jpg)

![Flu Lags](images/flu_lags.jpg)

![Partial Autocorrelation](images/partial_autocorr.jpg)

![Lead Indicator Forecasts](images/lead_indicator_forecast.jpg)

![8-week forecast](images/8wk_forecast.jpg)


## Getting started

```bash
git clone [repo URL]
cd [repo name]
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
`Obtain flu-trends.csv from above url and place it in the same folder as the jupyter notebook`
jupyter notebook flu_forecast.ipynb
```

**Main libraries:** Pandas, NumPy, scikit-learn, Statsmodels, Matplotlib, Seaborn.

## Limitations

- Test RMSE is higher than training RMSE, and the test period includes large peaks that are hard to forecast.
- Missing lag values at the start of the series are filled with 0, which distorts the earliest rows.
- The eight-week model uses only lags of flu visits, not the search terms.
- There is no simple baseline (such as "next week equals this week") to compare against, and the evaluation uses a single train/test split.
- Lag-based models can only forecast steps whose lagged values are already available.

## Possible next steps

- Compute RMSE for both single-step models and add a naive baseline.
- Add the search-term lags to the eight-week model.
- Evaluate with rolling-origin (walk-forward) validation.
- Try gradient boosting or a dedicated model such as SARIMAX.

## Licence

© 2026 Swee Hing Lee (All rights reserved)

This repository is publicly viewable for portfolio and evaluation purposes only; it is not open source.

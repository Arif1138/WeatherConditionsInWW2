# Estimating daily maximum temperatures

How much does a random forest improve on a linear baseline when both models use the same station and weather records? The [notebook](WeatherConditionsInWorldWarTwo.ipynb) compares two regressors on historical observations from World War II.

## Results recorded in the notebook

| Regressor | Test R² |
| --- | ---: |
| Linear regression | 0.440 |
| Random forest | 0.952 |

Both models use the same 75/25 random row split with `random_state=15`. Records from a station can appear in both sets. These results measure performance on held-out rows. Forecasting future dates or generalizing to unseen stations would require separate evaluations.

## Run the comparison

```bash
git clone https://github.com/Arif1138/WeatherConditionsInWW2.git
cd WeatherConditionsInWW2
python -m pip install jupyterlab pandas numpy seaborn matplotlib scikit-learn joblib
```

Get the two input files from [Weather Conditions in World War Two](https://www.kaggle.com/datasets/smid80/weatherww2) and place them beside the notebook. The repository does not include the CSVs.

- `Summary of Weather.csv`
- `Weather Station Locations.csv`

Start `jupyter lab`, open the notebook and run all cells in order. The last cell writes `LinearRegressionModel.pkl`, `RandomForestRegressionModel.pkl` and `scaler.pkl` in the working directory.

## Modeling decisions

1. Clean trace precipitation and snowfall values, then join the observations to station locations using `STA` and `WBAN`.
2. Keep numeric records and remove the target and related temperature columns from the feature set.
3. Fit the scaler on the training rows and apply it to both splits.
4. Evaluate both regressors on the same held-out rows.

A useful next experiment is to hold out complete stations and measure how much the R² changes.

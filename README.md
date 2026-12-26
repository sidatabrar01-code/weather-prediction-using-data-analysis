# Temperature forecasting for Indian cities

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-17465A?logo=scikitlearn) ![TensorFlow](https://img.shields.io/badge/TensorFlow-343434?logo=tensorflow)

**Can a model forecast temperature more accurately than simply repeating yesterday’s readings?** This [Jupyter notebook](weather_prediction_using_data_analysis.ipynb) compares a Random Forest and an LSTM with two simple forecasts at 6, 12, 18 and 24 hours ahead.

## Run the demo

Open the notebook in Google Colab and run all cells. The default simulation generates a year of temperatures with daily cycles, seasonal variation and noise. No Google Drive access is needed for this mode. For a local installation with Python 3.12, run these commands in a virtual environment from the project folder.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Set USE_LSTM to False for a faster run without neural network training. Restart and run all cells after changing settings.

## Synthetic example

![Forecast curves and mean absolute error by horizon on simulated data](docs/comparison.png)

[Example scores in CSV format](docs/metrics.csv) · These scores demonstrate the workflow only. They do not measure forecasting performance in any city.

## Use historical IMDAA data

The original experiment used IMDAA_merged_1.08_1990_2020.nc, a merged NetCDF file covering 1990–2020. It is not included. Supply a compatible file with TMP_2m in Kelvin, time, latitude and longitude dimensions, and one-dimensional lat and lon coordinates. The notebook selects the nearest grid point, which may differ from a weather station in the city.

1. Mount Google Drive in Colab or use a local path.
2. Set DEMO to False and update NC in the first code cell.
3. Select Bengaluru, Delhi, Mumbai, Chennai, Kolkata, Hyderabad, Ahmedabad or Pune.
4. Run all cells. The output folder under results contains metrics.csv, predictions.csv, comparison.png and, when the last week is complete, forecast.csv. The final forecast starts at the end of the dataset, not today.

## How the experiment works

Each sample uses 28 six-hour readings from the previous week. The model predicts the following four temperatures in one pass. Windows containing gaps are excluded. No hourly interpolation is used.

| Method | Prediction strategy |
| --- | --- |
| Persistence | Repeat the latest temperature |
| Previous day | Reuse the temperature at the same time yesterday |
| Random Forest | Fit 60 trees to the 28 readings as individual features |
| LSTM | Read the same temperatures in sequence and output four values |

The first 70% of timestamps form the training period, the next 15% validation and the final 15% testing. Target windows crossing a boundary are excluded. Each new forecast may use observations available by that time. The LSTM scaler uses training inputs only. Validation loss controls early stopping.

Compare models at the same horizon using mean absolute error (MAE) and root mean squared error (RMSE), both in °C. Lower values are better. RMSE penalizes large misses more heavily.

## Why earlier scores were retired

The original target_next column contained future temperatures. The forest used it as a feature, and the final LSTM input row included the exact target. The original scaler also saw test data. This revision separates inputs and targets before fitting. Historical results need a fresh run.

## Next experiments

Compare errors by season and city, repeat the evaluation across several years and test whether adding lagged precipitation improves next-day forecasts. Keep each test period untouched during model selection.

[Sidat Abrar Idrish](https://www.linkedin.com/in/sidat-abrar-idrish-06026225a/)

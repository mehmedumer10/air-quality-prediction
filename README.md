<p align="center"><img src="docs/images/banner.jpg" alt="Air quality prediction banner" width="100%"></p>

# Air quality prediction

Three air-quality studies with one workflow: forecasting the daily US Air Quality Index, predicting particulate levels in Sofia from weather, and classifying European monitoring stations.

<p align="center"><img src="docs/images/how-it-works.png" alt="How Air quality prediction works" width="100%"></p>

<p align="center"><img src="docs/images/results.png" alt="Air quality prediction results" width="100%"></p>

## 1. US daily AQI forecasting

- **Data:** [US Air Quality 1980-present](https://www.kaggle.com/datasets/calebreigada/us-air-quality-1980present): 5.6 million daily AQI records for US metropolitan areas, joined with city location and population.
- **Exploration:** site map, national and state AQI trends with health bands, seasonal decomposition, autocorrelation and gaps in monitoring.
- **Forecasting:** past windows of AQI predict the next day. Training, validation and test periods follow the calendar, so the model never sees the future.

| Model | RMSE (standardised) | MAE | R² |
| --- | --- | --- | --- |
| **XGBoost** | **0.619** | **0.401** | **0.591** |
| MLP | 0.620 | 0.402 | 0.590 |
| Linear regression | 0.623 | 0.403 | 0.586 |
| Decision tree | 0.637 | 0.411 | 0.567 |
| Random forest | 0.677 | 0.447 | 0.511 |
| KNN | 0.869 | 0.572 | 0.192 |

A linear model is almost as good as XGBoost, which says most of the signal is in recent AQI itself. Weather forecasts would be the next feature to add.

## 2. Sofia PM10 from weather

- **Data:** the [Sofia air quality dataset](https://www.kaggle.com/datasets/hmavrodiev/sofia-air-quality-dataset): 199,204 citizen-sensor readings of PM10, PM2.5, temperature, humidity and pressure.
- **Result:** the best model, a random forest, reaches R² 0.14. Weather alone explains little of the particulate level; traffic and heating data would be needed. This negative result is reported as it is.

## 3. European pollutant classification

- **Data:** the Kaggle dataset *Air Quality Assessment Methods and Measurements*, built from European Environment Agency station records: 77,835 sampling points after cleaning.
- **Task:** predict which pollutant a sampling point measures from its station metadata.
- **Result:** random forest 42.9% accuracy (F1 0.43), ahead of XGBoost at 41.3%. A useful baseline, not a reliable classifier.

## What is in this repository

| File | Purpose |
| --- | --- |
| `us_aqi_forecasting.ipynb` | US AQI exploration, time-ordered split and six tuned regressors |
| `sofia_pm10_from_weather.ipynb` | Sofia sensor data, weather features and tuned regressors for PM10 |
| `europe_pollutant_classification.ipynb` | European station metadata and six classifiers |

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)

## License

MIT. See [LICENSE](LICENSE).

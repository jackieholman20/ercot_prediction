# Application-Based Project: Next-day Electricity Load Forecasting in Texas

In this application-based project, I aim to predict next-day hourly electricity load for the Electric Reliability Council of Texas (ERCOT) using past load, calendar information, and weather forecasts.

---

## Data

I collected all data for this project from open-access sources, including temperature data across Texas and ERCOT electricity load. Weather inputs come from Open-Meteo (https://open-meteo.com), which provides a free open-source weather API of national data from weather services forecast models. The forecast used is the 48-hour-ahead GFS forecast from Open-Meteo's Previous Runs API, which gives the weather prediction 48 hours prior. Hourly energy load comes from ERCOT’s Hourly Load Data Archives  (https://www.ercot.com/gridinfo/load/load_hist). ERCOT publishes one Excel file per year giving hourly load in megawatts (MW) for each of its eight weather zones and for the ERCOT system total. All data is downloaded from 2021-2026. 
The load data was joined with the weather forecasts at the UTC hour and reshaped into one sample per day with 24 hourly loads, yielding 2,002 daily forecasting samples for the 5 years covered. 
All data preprocessing is covered in ercot_load_forecasting.ipynb and the clean data file used is ercot_load_weather_clean.csv

---

## Approach

Data is split in three by time: train Apr 2021 – Dec 2024, validation 2025, test Jan – Oct 2026 (test used once).
| Model | Input |
|---|---|
| Seasonal naive | Same hours one week earlier |
| Gradient boosting | 92 hand-made features |
| MLP | 92 hand-made features |
| LSTM | Past 168 hours + tomorrow's inputs |
| LSTM + attention | Past 168 hours + tomorrow's inputs |
| Transformer | Past 168 hours + tomorrow's inputs |

--- 

## Results
Final model (Transformer) on the 2026 test set:

| Model | MAE (MW) | MAPE | Peak-hour MAE (MW) |
|---|---|---|---|
| Seasonal naive | 4,569 | 7.9% | 6,145 |
| Gradient boosting | 4,197 | 6.8% | 5,423 |
| **Transformer** | **1,980** | **3.2%** | **2,954** |


--- 

## Repository Structure
```
├── ercot_load_forecasting.ipynb    # data cleaning: weather pivot, ERCOT files, UTC join
├── ercot_models.ipynb              # samples, baselines, MLP, LSTM, attention, Transformer, evaluation
├── ercot_load_weather_clean.csv    # cleaned hourly dataset (load + forecast temperature)
└── README.md
```

---

## Data sources and acknowledgments

- ERCOT Hourly Load Data Archives: https://www.ercot.com/gridinfo/load/load_hist
- Weather data by [Open-Meteo.com](https://open-meteo.com) (Zippenfenig, 2023, https://doi.org/10.5281/ZENODO.7970649), NOAA GFS model

# Smart Recycling: Fill-Level Forecasting

Forecasting part of the interdisciplinary project **Smart Recycling: Fill-Level Forecasting and Dynamic Routing**.
Istanbul Arel University, Computer Engineering (CEN) Department, Fall 2026.

**Author of this part:** Mahamadou Massaman Traore

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1MqQ2YWObKc850eRhqZ95SjGWP7uayRVc?usp=sharing)

---

## 1. Project idea

Recycling bins are emptied every week on a fixed schedule. The truck does not know how full the bins are. Some bins overflow. Other bins are almost empty.

Our system measures the fill level with an ultrasonic sensor, **forecasts** the next fill level, and plans routes that visit only the bins that will be full.

This repository contains the **forecasting** part.

## 2. How the data is collected

- Sensor: HC-SR04 ultrasonic sensor on the bin lid.
- Board: NodeMCU (ESP8266) with a small OLED screen.
- The node sends JSON messages by **MQTT** to the HiveMQ broker (`broker.hivemq.com`).
- Topics: `waste/<bin_id>/telemetry` and `waste/<bin_id>/status`.
- Example message: `{"device":"bin_68","distance_cm":15.1,"fill_pct":67}`

![Test setup](images/test_setup.jpg)

![OLED screen](images/oled_screen.jpg)

## 3. Data files

| File | Bin | Date | Readings | Time span | Time between readings |
|------|-----|------|----------|-----------|-----------------------|
| `Bin_1.xlsx` | bin_68 | 01.12.2026 | 12 | 16:04:42 to 16:24:59 (about 20 min) | 0.6 to 3.6 min (irregular) |
| `Bin_2.xlsx` | bin_48 | 04.12.2026 | 19 | 14:10:12 to 17:10:24 (about 3 h) | about 10 min |

Columns: `timestamp`, `date`, `time`, `topic`, `device`, `distance_cm`, `fill_pct`, `status`, `raw_payload`.

Only the telemetry rows are used. The status rows (`going_to_sleep`) are removed.
No distance or fill value is missing in the two files.

**Important:** these records are very short. They are a first test, not a full study.

## 4. Fill percent formula

The fill percent in the logs matches a straight line fitted on each bin:

- **bin_68:** `Fill (%) = 86.08 - 1.264 x distance (cm)`
- **bin_48:** `Fill (%) = 89.49 - 1.870 x distance (cm)`

The result is clipped to 0 to 100. The mean error is 0.41 point (bin_68) and 0.18 point (bin_48).

## 5. Method

1. Load the Excel files and keep the telemetry rows.
2. Sort by time and build one series per bin.
3. Split in time order: first 80% for training, last 20% for test (at least 2 points).
   - bin_68: 10 training points and 2 test points.
   - bin_48: 16 training points and 3 test points.
4. Train two models:
   - **Holt-Winters** (exponential smoothing, additive trend, no seasonal part).
   - **ARIMA(1,1,1)**.
5. Evaluate with **MAE** and **RMSE**.
6. Calculate parameters for the software twin (last fill, mean rise, standard deviation of changes).

## 6. Results

| Bin | Model | MAE (%) | RMSE (%) | Score (100 - MAE) |
|-----|-------|---------|----------|-------------------|
| bin_68 | Holt-Winters | 35.69 | 50.05 | 64.3 |
| bin_68 | ARIMA(1,1,1) | 33.18 | 41.33 | 66.8 |
| bin_48 | Holt-Winters | 20.55 | 21.65 | 79.4 |
| bin_48 | ARIMA(1,1,1) | 24.21 | 25.75 | 75.8 |

![Forecast results](images/forecast_results.png)

Software twin parameters:

| Bin | Last fill (%) | Mean rise per reading | Std of changes |
|-----|---------------|-----------------------|----------------|
| bin_68 | 14.0 | 8.20 | 21.63 |
| bin_48 | 67.0 | 9.07 | 20.17 |

### What the results show

- **No model is best on both bins.** ARIMA is better for bin_68. Holt-Winters is better for bin_48.
- **Emptying events** (sudden drops such as 80% to 14%) cause the largest errors.
- The test sets are very small (2 and 3 points). One jump changes the result a lot.
- The score `100 - MAE` shows closeness in percentage points. It is **not** an accuracy for the 80% threshold decision.
- The standard deviation is high because it includes the emptying drops.

## 7. How to run

### Option A: Google Colab (easiest)

1. Click the **Open in Colab** badge above.
2. Upload `Bin_1.xlsx` and `Bin_2.xlsx` in the Colab file panel.
3. Click **Runtime > Run all**.

### Option B: on your computer

1. Download this repository (green **Code** button > **Download ZIP**).
2. Install the packages: `pip install -r requirements.txt`
3. Open `smart_recycling_forecasting.ipynb` in Jupyter or VS Code.
4. Keep the two Excel files in the same folder as the notebook.
5. Run all cells.

## 8. Next steps

- Handle emptying events (treat drops as reset events).
- Use rolling (walk-forward) validation instead of one 80/20 split.
- Clip all forecasts to the range 0 to 100.
- Run the final models on longer data.

## 9. Repository files

```
smart_recycling_fill_level_forecasting/
├── README.md
├── requirements.txt
├── smart_recycling_forecasting.ipynb
├── Bin_1.xlsx
├── Bin_2.xlsx
└── images/
    ├── test_setup.jpg
    ├── oled_screen.jpg
    └── forecast_results.png
```

## 10. References

- Fokker, E., Koch, T., & Dugundji, E. R. (2023). Short-term time series forecasting for multi-site municipal solid waste management. *Procedia Computer Science, 220*, 170-179. https://doi.org/10.1016/j.procs.2023.03.024
- Winters, P. R. (1960). Forecasting sales by exponentially weighted moving averages. *Management Science, 6*(3), 324-342.
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
- Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. *Proceedings of the 9th Python in Science Conference*, 92-96.

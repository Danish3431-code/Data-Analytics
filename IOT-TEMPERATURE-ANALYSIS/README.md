# Room Temperature Analysis and Prediction

> **Note:** The dataset is simulated and was created for practice. It follows the format of an ESP32 + DHT11 logger (one reading every 10 minutes), but it was not recorded by real hardware. The results describe this sample data only.

## Goal

To practise a small IoT data workflow: clean room temperature and humidity readings, compare day and night temperatures, and build a simple moving-average forecast for the next day.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook (in VS Code)

## Dataset

`data/raw/room_temperature_data.csv` has 711 raw rows covering 5 days (23 to 27 November 2026), with one reading every 10 minutes.

| Column | Meaning |
|---|---|
| Timestamp | Date and time of the reading |
| Temperature_C | Room temperature in degrees Celsius |
| Humidity_pct | Relative humidity in percent |

The data includes problems a low-cost sensor can produce: duplicate rows, failed readings (missing values), two impossible spike values (85 C) and a gap of about two hours on 25 November.

## Data Cleaning

- Removed **4 duplicate rows**
- Removed **4 rows with missing values** (3 temperature, 1 humidity)
- Removed **2 impossible readings** (temperature outside 0 to 50 C)
- Converted the timestamp to a proper date and time
- Added `Date`, `Hour` and `Period` columns (Day = 6 AM to 6 PM, Night = the rest)

After cleaning, **701 readings** remained.

## Key Findings

- Average temperature: **17.7 C** (lowest 12 C, highest 24 C)
- Average humidity: **56.3 %**
- Day average **19.3 C** compared with night average **16.2 C**
- Hottest hour on average: **14:00**, coolest hour on average: **02:00**
- Humidity moves in the opposite direction to temperature during the day.

## Prediction Method

For each hour of the day, tomorrow's temperature is the **average of the same hour over the last 3 days** (a moving average). To check it, the last recorded day was predicted from the days before it.

- Forecast average for tomorrow: **18.0 C**
- Backtest error (MAE): **1.97 C**

The error is fairly large because the last day was warmer than the days before it. A moving average cannot react to a sudden change in weather.

## Charts

### Temperature over Time
![Temperature over time](images/1_temperature_over_time.png)

### Average Temperature and Humidity by Hour
![Hourly pattern](images/2_hourly_pattern.png)

### Day vs Night
![Day vs Night](images/3_day_vs_night.png)

### Forecast for Tomorrow
![Forecast for tomorrow](images/4_forecast_tomorrow.png)

## Limitations

- The data is simulated, so the patterns are only an example.
- Only 5 days are used, so the forecast is a simple baseline and not a weather prediction.
- A moving average ignores weather changes, trends and other factors.

## Future Work

Record real readings with an ESP32 and a DHT11 sensor and repeat the analysis on real data.

## How to Run

1. Install the libraries:
   ```
   pip install pandas matplotlib
   ```
2. Open `weather_analysis.ipynb` in VS Code or Jupyter.
3. Click **Run All**.

The notebook saves the four charts in `images/`, the cleaned data in `data/processed/` and the final numbers in `results/insights.txt`.

## Project Structure

```
IoT-Temperature-Analysis/
├── data/
│   ├── raw/room_temperature_data.csv
│   └── processed/room_temperature_cleaned.csv
├── images/
│   ├── 1_temperature_over_time.png
│   ├── 2_hourly_pattern.png
│   ├── 3_day_vs_night.png
│   └── 4_forecast_tomorrow.png
├── results/insights.txt
├── weather_analysis.ipynb
└── README.md
```

## Author

**Danish**
GitHub: [Danish3431-code](https://github.com/Danish3431-code)

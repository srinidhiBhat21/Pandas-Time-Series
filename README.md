# Pandas-Time-Series

Link; https://roadmap.sh/projects/pandas-time-series
In this project, you will learn how Pandas handles dates and times by working with a light vehicle sales dataset from FRED (Federal Reserve Economic Data). You will not build any model; the focus is entirely on understanding time series data structures and the Pandas tools that come with them.
# Time Series Analysis – Light Vehicle Sales using Pandas

## Project Overview

This project explores **Time Series Analysis using Python and Pandas** with the Light Vehicle Sales dataset obtained from FRED (Federal Reserve Economic Data).

The main objective is to understand how Pandas handles date and time-based data, perform time-based aggregations, calculate sales changes, and visualize trends over time.

This project focuses on data analysis techniques rather than building machine learning models.

## Dataset

- **Source:** [FRED – Federal Reserve Economic Data](https://fred.stlouisfed.org/series/LTOTALNSA)
- **Dataset:** Light Weight Vehicle Sales (LTOTALNSA)
- **Data Type:** Monthly time series data
- **Target Column:** `LTOTALNSA`
- **Description:** Total light vehicle sales, not seasonally adjusted (in thousands of units).

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the vehicle sales dataset directly from FRED.
- Explored the dataset using `head()`, `shape()`, `info()`, and `isnull()`.
- Checked column data types and missing values.

### 2. DateTime Conversion
- Converted the observation date column into Pandas DateTime format using `pd.to_datetime()`.
- Set the date column as the DataFrame index.
- Explored the `DatetimeIndex` structure.

### 3. Date Range Creation
Practiced generating date ranges using `pd.date_range()` with different frequencies:

- `D` – Daily frequency
- `W` – Weekly frequency
- `ME` – Month-end frequency

### 4. Time-Based Resampling
Used the Pandas `.resample()` function to aggregate sales data:

- Monthly sales totals
- Quarterly sales totals

### 5. Shifting Time Series Data
- Applied `.shift(1)` to create a column containing previous month's sales.
- Compared current sales with previous-period values.

### 6. Period-over-Period Analysis
Used:

- `.diff()` to calculate absolute changes in sales.
- `.pct_change()` to calculate percentage changes.

These operations help identify increases and decreases in vehicle sales over time.

### 7. Rolling Mean Calculation
- Applied `.rolling(window=12).mean()` to calculate a 12-month rolling average.
- Used the rolling mean to smooth short-term fluctuations and understand longer-term trends.

### 8. Data Visualization
Created a time series line chart using Matplotlib to compare:

- Original vehicle sales
- 12-month rolling mean

## Key Pandas Functions Practiced

| Function | Purpose |
|---|---|
| `pd.read_csv()` | Load CSV data |
| `pd.to_datetime()` | Convert dates into DateTime format |
| `set_index()` | Set date as DataFrame index |
| `pd.date_range()` | Generate date ranges |
| `.resample()` | Aggregate data based on time frequency |
| `.shift()` | Shift values by a specified period |
| `.diff()` | Calculate period-over-period differences |
| `.pct_change()` | Calculate percentage changes |
| `.rolling()` | Perform rolling window calculations |
| `.mean()` | Calculate average values |

## Key Learnings

Through this project, I learned:

- How Pandas handles time series data using `DatetimeIndex`.
- How to generate date ranges with different frequencies.
- How to aggregate time series data into monthly and quarterly periods.
- How to compare current values with previous-period values.
- How differencing helps understand changes in time series data.
- How rolling averages help identify underlying trends.
- How to visualize time-based patterns using Matplotlib.

## Conclusion

This project provided hands-on experience with time series operations in Pandas. Working with vehicle sales data helped me understand how to manipulate date-based datasets, calculate period-wise changes, and identify trends through rolling averages.

It strengthened my understanding of an important part of data analytics: working with time-dependent data.

---


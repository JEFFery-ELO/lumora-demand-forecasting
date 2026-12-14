# How Many Orders Should We Plan For? Demand Forecasting with Time Series in Python

**Author:** Eloghosa Jeffery Godwin
Completed as part of the Data Science with AI & Machine Learning Bootcamp (10Alytics).

## The business question

Lumora Living is a fictional online home-goods retailer selling furniture, lighting, kitchenware and décor in Europe, North America and Asia-Pacific. In 2025 its planning team guessed demand wrong twice: warehouses were overloaded in November and overstocked in January. Leadership wanted a **data-driven forecast of monthly orders for 2026** to plan stock, staffing and marketing.

1. Is demand growing, and by how much each year?
2. Are there regular weekly and yearly patterns?
3. Which forecasting method predicts demand most accurately?
4. How many orders should Lumora plan for in each month of 2026?

## Data

The analysis uses a **synthetic training dataset** of daily sales from 1 January 2021 to 31 December 2025, with orders, revenue, website visits, marketing spend and sale days.

The dataset was provided by the bootcamp and **is not included in this repository**. All results and charts are saved in the notebook, so you can follow the full analysis without it.

## What I did

- **Cleaned the time series:** converted dates from text, removed 8 duplicate rows, sorted rows that were out of time order, added 9 missing dates with `asfreq`, and filled gaps by interpolation instead of the median, so each gap reflects the neighbouring days
- **Handled an anomaly:** replaced a website-outage day (14 September 2023, when only 41 orders came in) and interpolated it. I kept the Black Friday spikes, because they are real demand that repeats every year.
- **Transformed the data:** resampled to weekly and monthly totals, and added rolling averages, lags and year-on-year growth
- **Found the patterns:** the long-term trend, plus weekly and yearly seasonality
- **Compared four forecasting methods** by training on 2021–2024 and testing on 2025, scored with MAE and MAPE
- **Forecast 2026** with the best method, trained on all available data

## Results

### Forecast accuracy on 2025 (held-out year)

| Method | MAE (orders per month) | MAPE |
|---|---|---|
| Naive (repeat last known month) | 9,114 | 21.7% |
| Same month last year | 5,206 | 11.4% |
| **Same month last year + growth** | **667** | **1.5%** |
| **Linear Regression** | **698** | **1.6%** |

The two best methods use both the **season** (same month last year) and the **trend** (growth). A good forecast didn't need a complicated model, just the right information.

### Key findings

1. **Demand grows about 12.7% a year**, from 338,000 orders in 2021 to 546,000 in 2025.
2. **Weekly pattern:** Sunday and Monday are the busiest days, and Saturday is the quietest.
3. **Yearly pattern:** January and February are the quietest months. November (Black Friday) and December (Christmas) are the busiest.
4. **2026 forecast:** about **615,000 orders (+12.6%)**, peaking at about **71,000 in November**, with fewer than 40,000 in January and February.

### Recommendations

| Area | Recommendation |
|---|---|
| Inventory | Buy stock for about 12% growth, and build up stock from October for the November–December peak |
| Staffing | Hire temporary warehouse staff for November–December, and schedule more staff on Mondays |
| Marketing | Run campaigns in January–February, when demand is lowest |
| Forecasting | Update the forecast monthly as new data arrives, and keep comparing methods using MAPE |

## Files

| File | Description |
|---|---|
| `Lumora_Living_Time_Series_Forecasting.ipynb` | The full analysis, with code, charts and commentary |
| `requirements.txt` | Python packages needed |

## How to run

To rerun the analysis, place `lumora_daily_sales.csv` in the same folder as the notebook and run all cells in Jupyter or Google Colab.

```bash
pip install -r requirements.txt
```

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn

# U.S. Inflation Analysis and Forecasting (2000–2026)

## Project Overview

In this project, I looked at how inflation in the United States changed between 2000 and 2026 using monthly Consumer Price Index (CPI) data. I wanted to understand how inflation behaved over time, identify periods of unusually high and low inflation, and find out which of two forecasting models performed better.

## Research Objectives

- Understand historical inflation trends in the United States.
- Measure how much inflation varied over the study period.
- Identify periods of unusually high and low inflation.
- Develop and compare the Naïve and AR(1) forecasting models.
- Determine which model provided more accurate short-term inflation forecasts.

## Data Source

I obtained the data from Federal Reserve Economic Data (FRED), maintained by the Federal Reserve Bank of St. Louis. The dataset contains monthly Consumer Price Index data for All Urban Consumers (CPIAUCSL), published by the U.S. Bureau of Labor Statistics and adjusted for seasonal variation.

Source: https://fred.stlouisfed.org/series/CPIAUCSL

## Methodology

I started by calculating year-over-year inflation rates using the monthly CPI data. I then calculated several descriptive statistics, including the mean, median, standard deviation, skewness and kurtosis, to better understand the distribution of inflation.

I also used Z-scores to identify inflation rates that were unusually high or low compared with the historical average. Line charts and a histogram helped me examine the trends and distribution of inflation.

For the forecasting part of the project, I used two models:

- **Naïve Model:** This model assumes that next month's inflation rate will be the same as the current month's inflation rate.
- **AR(1) Model:** This model uses the previous month's inflation rate and coefficients estimated from historical data to forecast the next month's inflation rate.

I divided the data into training and testing periods and compared the performance of both models using 67 matched testing observations.

## Descriptive Statistical Results

| Statistical Measure | Result |
|---|---:|
| Mean Inflation | 2.60% |
| Median Inflation | 2.41% |
| Maximum Inflation | 8.98% |
| Minimum Inflation | -1.96% |
| Standard Deviation | 1.71 percentage points |
| Skewness | 1.07 |
| Excess Kurtosis | 2.69 |
| Unusually High Inflation | 5.00% |
| Unusually Low Inflation | 1.56% |

## Interpretation of Results

The average inflation rate over the study period was 2.60%, while the median was 2.41%. The mean was higher than the median because periods of very high inflation pulled the average upward.

The histogram showed that most inflation observations were concentrated between approximately 1% and 4%. The positive skewness of 1.07 was also consistent with the longer tail toward higher inflation rates.

Using Z-scores, I found that 5% of the valid inflation observations were classified as unusually high, while 1.56% were classified as unusually low.

## Forecasting Results

| Performance Metric | Naïve Model | AR(1) Model |
|---|---:|---:|
| Mean Error (ME) | 0.04% | 0.19% |
| Mean Absolute Error (MAE) | 0.34% | 0.36% |
| Mean Squared Error (MSE) | 0.000021 | 0.00002416 |
| Root Mean Squared Error (RMSE) | 0.46% | 0.49% |
| Testing Observations | 67 | 67 |

The results showed that the Naïve model performed better than the AR(1) model during the testing period.

Compared with the AR(1) model, the Naïve model reduced:

- MAE by 5.58%.
- MSE by 13.07%.
- RMSE by 6.76%.

One possible reason for this result is that the AR(1) model was estimated using data before 2021. The behavior of inflation during and after the pandemic may have been different from what the model learned from earlier observations.

The results also show that using a more complex forecasting model does not always lead to better predictions.

## Model Recommendation

Based on my findings, I would recommend the Naïve model for one-month-ahead inflation forecasting within the scope of this project. Although it is a simple model, it produced lower forecast errors than the AR(1) model during the testing period.

However, I would not conclude that the Naïve model is always better. Its performance may change depending on the period being studied and the economic conditions at the time.

## Limitations

One limitation of this project is that both models depend on past inflation rates. They do not directly account for other factors that can affect inflation, such as interest rates, energy prices, labor market conditions and supply disruptions.

There were also some missing observations in the dataset, which reduced the number of observations available for testing.

Future analysis could include other economic variables and forecasting methods to determine whether they improve forecast accuracy.

## Tools and Skills Used

- Microsoft Excel
- Data cleaning and preparation
- Descriptive statistics
- Z-score analysis
- Economic data analysis
- Time-series forecasting
- Autoregressive modeling
- Forecast performance evaluation
- Data visualization
- Economic interpretation

## Project Workbook

[Download the Excel workbook](./US_Inflation_Analysis_and_Forecasting.xlsx)

The workbook contains the CPI dataset, statistical calculations, charts, forecasting models, model comparisons and my interpretation of the results.

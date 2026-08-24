Time Series Forecasting – Lab Experiment 02
Implementation of Moving Average and Exponential Smoothing Forecasting
Aim

To implement and compare Moving Average Forecasting and Simple Exponential Smoothing using Python on monthly sales data.

Tools & Technologies
Python
Jupyter Notebook
Pandas
Matplotlib
Statsmodels
Tasks Covered

Task 1 – Create and Visualize Dataset

Created a 12-month sales dataset.
Displayed the dataset.
Visualized monthly sales using a line graph.
Observed the overall sales trend.

Task 2 – Moving Average Forecasting

Implemented a 3-month Moving Average.
Displayed actual sales and moving-average values.
Generated a one-step-ahead forecast.
For the given dataset, the next-month Moving Average forecast is 185.

Task 3 – Simple Exponential Smoothing

Implemented Simple Exponential Smoothing using statsmodels.
Generated fitted/smoothed values.
Forecasted sales for the next month.
Visualized actual and smoothed sales.

Task 4 – Comparison

Compared the 3-month Moving Average and Simple Exponential Smoothing forecasts.
Plotted actual sales along with both smoothed series.
Practice Problems

The notebook also includes:

3-month Moving Average
Comparison of 3-month and 5-month Moving Averages
Simple Exponential Smoothing
Comparison of Moving Average and Exponential Smoothing
Effect of a sudden change in the latest observation
Forecasting using a 24-month dataset with 3-month and 6-month Moving Averages and Exponential Smoothing
Key Concepts

Moving Average:
Calculates the average of a fixed number of recent observations. All observations within the selected window receive equal weight.

Simple Exponential Smoothing:
Assigns greater importance to recent observations and progressively less importance to older observations.

Key Observations
The first two values of a 3-month Moving Average are missing because three observations are required.
A larger Moving Average window produces a smoother series.
A larger window is less responsive to sudden changes.
Exponential Smoothing gives more importance to recent observations.
Different forecasting methods can produce different forecasts because they use different weighting approaches.
Conclusion

Moving Average and Simple Exponential Smoothing are useful techniques for smoothing and forecasting time-series data. Moving Average uses a fixed window with equal weights, while Exponential Smoothing gives greater importance to recent observations. The experiment demonstrates how both methods can be applied and compared using Python.

Files
Time_Series_Forecasting_Exp02.ipynb — Jupyter Notebook containing the complete implementation, outputs, graphs, and practice problems.

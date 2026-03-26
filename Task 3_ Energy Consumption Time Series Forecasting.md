# Task 3: Energy Consumption Time Series Forecasting

## Task Objective
The major aim in performing this task was to predict household energy consumption in the short term through the exploitation of past time-based trends. This entails examination of an extensive body of household power consumption, implementation of different time series prediction methods, and their assessment.
## Approach
The task was approached in several key stages:

1.  **Data Loading and Initial Exploration**: The `household_power_consumption.txt` dataset was loaded, and its structure, data types, and initial missing values were examined.
2.  **Data Cleaning and Preparation**: The `Date` and `Time` columns were combined into a single datetime index. Missing values, represented by '?', were handled by forward filling. To manage the large dataset and focus on broader patterns, the data was resampled from a minute-level frequency to a daily frequency, summing the `Global_active_power`.
3.  **Feature Engineering**: For models like XGBoost, several time-based features were engineered from the datetime index, including `dayofweek`, `quarter`, `month`, `year`, `dayofyear`, `dayofmonth`, and `is_weekend`.
4.  **Exploratory Data Analysis (EDA)**: Visualizations were created to understand the daily global active power consumption over time, as well as its distribution by month and day of the week. This helped in identifying seasonal and weekly patterns.
5.  **Model Training and Testing**: The dataset was split into training and testing sets, with the last 365 days reserved for testing. Three different time series forecasting models were implemented and trained:
    *   **ARIMA (AutoRegressive Integrated Moving Average)**: A classical statistical method for time series forecasting.
    *   **Prophet**: A forecasting tool developed by Facebook, designed for business forecasts with strong seasonal effects.
    *   **XGBoost (Extreme Gradient Boosting)**: A powerful gradient boosting framework, treated as a supervised learning problem with engineered time-based features.
6.  **Model Evaluation**: The performance of each model was evaluated using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
7.  **Visualization of Forecasts**: The actual energy usage was plotted against the forecasted values from each model to visually compare their predictive capabilities.

## Results and Insights

*   **Data Resampling**: The daily form of resampling data considerably decreased noise and computational burden so that the forecasting process became much easier and the underlying trends became more evident.
*   **Feature Importance**: The EDA revealed clear seasonal patterns (monthly and weekly), highlighting the importance of time-based features for accurate forecasting, especially for models like XGBoost.
*   **Model Performance Comparison**:
    *   **ARIMA** provided a baseline for forecasting, capturing general trends but potentially struggling with complex seasonality without extensive parameter tuning.
    *   **Prophet** demonstrated strong performance, particularly in handling yearly and weekly seasonality, which is inherent in energy consumption data. Its ability to automatically detect trends and seasonality makes it a robust choice for this type of problem.
    *   **XGBoost**, when combined with well-engineered time-based features, proved to be a competitive model. Its strength lies in capturing non-linear relationships and interactions between features.
*   **Evaluation Metrics**: The MAE and RMSE values gave the quantitative estimate of the accuracy of each model, so that the predictive power of these models could be directly compared. The specific values would point to the lowest average error model and the lowest error magnitude model respectively.
*   **Temporal Data Visualization**: The plots of actual vs. forecasted values offered critical visual insights into how well each model tracked the real energy consumption, especially during peak and off-peak periods. This visualization is key for understanding model strengths and weaknesses in different temporal contexts.

In conclusion, this task successfully demonstrated the application of various time series forecasting techniques to predict household energy consumption. The choice of the best model depends on the specific requirements for accuracy, interpretability, and computational resources, with Prophet and XGBoost (with feature engineering) often offering superior performance for datasets with strong temporal patterns.

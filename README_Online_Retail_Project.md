# Online Retail Sales Analysis and Forecasting

A Python-based analysis of an online retail transactions dataset. This notebook explores transaction-level sales, builds regression models for transaction amount estimation, segments customers with K-Means, and forecasts daily sales using ARIMA.

## Project overview

The notebook is organised into four main stages:

1. **Data cleaning and exploratory data analysis (EDA)**
   - Loads the online retail transaction CSV.
   - Removes rows with missing values and duplicate records.
   - Filters out non-positive quantities and unit prices.
   - Converts invoice dates to datetime and caps outliers in quantity and unit price using the IQR method.
   - Creates transaction amount and time-based features.
   - Explores sales by month, weekday, product and country.

2. **Transaction amount modelling**
   - Uses Quantity, UnitPrice, transaction month, weekday, hour and encoded Country features.
   - Compares Linear Regression, Decision Tree Regressor and Gradient Boosting Regressor.
   - Evaluates models with MAE, RMSE and R².
   - Compares actual and predicted values and inspects residuals and feature importance.

3. **Customer segmentation**
   - Aggregates customer transaction count, total quantity purchased, total spending and average transaction value.
   - Standardises customer features with StandardScaler.
   - Uses the elbow method to inspect cluster counts and applies K-Means with four clusters.
   - Uses PCA to project customer segments into two dimensions for visualisation.

4. **Daily sales forecasting**
   - Aggregates transaction amounts into a daily sales time series.
   - Examines the series with a seven-day moving average and Augmented Dickey-Fuller stationarity test.
   - Fits an ARIMA model on the training portion of the time series.
   - Evaluates test-period predictions using MAE and RMSE.
   - Generates a seven-day forecast.

## Technologies

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook / Google Colab

## Models and methods

- Linear Regression
- Decision Tree Regressor
- Gradient Boosting Regressor
- K-Means clustering
- Principal Component Analysis (PCA)
- ARIMA time-series forecasting
- IQR-based outlier capping
- StandardScaler
- Augmented Dickey-Fuller (ADF) stationarity test

## Dataset

The notebook expects a CSV file named:

`Online Retail.xlsx - Online Retail.csv`

Place the dataset in the notebook's working directory, or update the file path in the data-loading cell.

The notebook uses fields including `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID` and `Country`.

## How to run

1. Open `Online_Retail_Sales_Analysis_and_Forecasting.ipynb` in Google Colab or Jupyter Notebook.
2. Upload the dataset or update the CSV path.
3. Install any missing dependencies (for example, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` and `statsmodels`).
4. Run the notebook cells from top to bottom.

## Important modelling note

In the transaction amount regression section, the target is calculated as:

`total_amount = Quantity * UnitPrice`

The model also uses `Quantity` and `UnitPrice` as input features. Therefore, this section estimates a value directly derived from its inputs; it should not be described as independent future-sales forecasting. The separate ARIMA section is the notebook's time-series forecasting component.

## Current scope and limitations

- The notebook is an exploratory portfolio project, not a production forecasting system.
- The regression target's mathematical relationship to two input features can make its performance look strong without demonstrating broader predictive generalisation.
- Customer cluster labels are illustrative and should be refined by examining the actual cluster summary before assigning business interpretations.
- The ARIMA order is manually specified after a basic stationarity check; further model diagnostics and comparison would strengthen the forecasting work.

## Author

**Chirag Jain**  
GitHub: [Chiiraag](https://github.com/Chiiraag)

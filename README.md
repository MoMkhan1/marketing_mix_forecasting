🚀 Marketing Mix Forecasting

Unlock the power of marketing analytics with a complete Econometrician workflow!
This project demonstrates how to forecast sales, quantify marketing impact, and optimize marketing budgets using time-series forecasting, regression modeling, and scenario analysis.

🎯 Project Overview

This project helps answer key business questions:

📈 Which marketing channels drive the most sales?

🔮 How can short-term sales be forecasted accurately?

💰 How should marketing budgets be allocated for maximum ROI?

Skills demonstrated: Marketing Analytics | Econometrics | Time-Series Forecasting | Scenario Analysis | Python Programming

🗂 Dataset

The dataset includes simulated weekly sales and marketing data for three brands: BrandA, BrandB, BrandC.

Key features:

Sales – Weekly sales

Digital_Spend, TV_Spend, Social_Spend – Marketing channel spend

Promotion – Promotion events (binary)

Price – Product price

Lagged sales & rolling averages for modeling

📁 Folder Structure
marketing_mix_forecasting/
│
├─ data/
│   ├─ raw/                # Raw simulated dataset
│   └─ processed/          # Cleaned & aggregated weekly dataset
├─ results/
│   └─ plots/              # All charts and visualizations
├─ scripts/
│   └─ utils.py            # Reusable functions for data, plotting, forecasting, modeling
├─ notebooks/
│   ├─ 01_data_cleaning.ipynb
│   ├─ 02_exploratory_analysis.ipynb
│   ├─ 03_time_series_forecasting.ipynb
│   ├─ 04_marketing_mix_modeling.ipynb
│   └─ 05_scenario_analysis.ipynb
├─ requirements.txt
└─ README.md

🔍 Project Workflow
1️⃣ Data Cleaning

Handle missing values and create lagged & rolling features

Aggregate daily data into weekly sales

Save cleaned dataset for analysis

2️⃣ Exploratory Analysis

Visualize weekly sales trends by brand

Plot marketing spend trends by channel

Scatter plots of sales vs. marketing spend

Correlation heatmaps of features

3️⃣ Time-Series Forecasting

Forecast weekly sales for each brand using ARIMA

Evaluate forecasts with RMSE & MAPE

Save actual vs predicted plots

4️⃣ Marketing Mix Modeling

Build OLS regression models:
Sales ~ Digital_Spend + TV_Spend + Social_Spend + Promotion + Price

Quantify channel contributions (%)

Visualize contributions with horizontal bar charts

5️⃣ Scenario Analysis

Simulate budget changes for each marketing channel

Predict total sales under different scenarios

Identify optimal budget allocation for maximum ROI

Save scenario plots

🛠 Technologies & Libraries

Python 3.x

Data Manipulation: pandas, numpy

Visualization: matplotlib, seaborn

Time-Series Forecasting: statsmodels (ARIMA)

Regression / Econometrics: statsmodels (OLS)

Reusable scripts: utils.py for modular functions

🚀 How to Run

Clone the repository:

git clone https://github.com/MoMkhan1/marketing_mix_forecasting.git
cd marketing_mix_forecasting


Install dependencies:

pip install -r requirements.txt


Run notebooks in order:

01_data_cleaning.ipynb → Clean & process data

02_exploratory_analysis.ipynb → Visualize trends & correlations

03_time_series_forecasting.ipynb → Forecast sales

04_marketing_mix_modeling.ipynb → Build marketing mix model

05_scenario_analysis.ipynb → Run scenario analysis

👤 Author

Mohammed Moniruzzaman Khan
GitHub: https://github.com/MoMkhan1
LinkedIn: https://www.linkedin.com/in/mohammed-moniruzzaman-khan
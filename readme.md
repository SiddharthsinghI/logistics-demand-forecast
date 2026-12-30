# Demand Forecast – Logistics

## Project Overview

The **Demand Forecast – Logistics** project focuses on predicting delivery demand for a last-mile delivery company over the next three months (January–March 2027).

The project uses historical logistics data to identify demand patterns, build forecasting models, evaluate prediction accuracy, and recommend suitable staffing and inventory levels across five delivery regions.

The main objective is to help logistics managers make better operational decisions through data-driven demand forecasting.

## Project Objectives

- Analyze historical delivery demand and identify trends.
- Understand regional and seasonal demand variations.
- Develop and compare predictive forecasting models.
- Forecast delivery demand for the next 90 days.
- Evaluate forecasting performance using MAPE and RMSE.
- Estimate regional delivery staffing requirements.
- Calculate packaging inventory requirements with safety stock.
- Develop actionable business recommendations.

## Dataset Information

A synthetic historical logistics dataset was generated for this project.

| Dataset Detail | Description |
|---|---|
| Records | 5,460 |
| Historical Period | January 2024 – December 2026 |
| Regions | 5 |
| Frequency | Daily |
| File Format | CSV |
| Target Variable | Orders Received |

### Delivery Regions

1. Central
2. East
3. North
4. South
5. West

### Dataset Columns

| Column | Description |
|---|---|
| date | Delivery date |
| region | Delivery region |
| orders_received | Total incoming orders |
| orders_delivered | Successfully delivered orders |
| orders_cancelled | Cancelled orders |
| avg_delivery_distance_km | Average delivery distance |
| rainy_day | Weather indicator |
| promotion_active | Promotion indicator |
| holiday | Holiday indicator |
| avg_delivery_time_min | Average delivery time |
| delivery_staff_available | Available delivery personnel |

**Note:** The dataset is synthetic and was generated for educational and analytical purposes. It does not represent actual company operational records.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11.9 | Programming language |
| Pandas | Data processing and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Model evaluation |
| Statsmodels | Time-series forecasting |
| Jupyter Notebook | Development and analysis |

## Project Workflow

### 1. Dataset Preparation

- Generated historical logistics data.
- Loaded the dataset using Pandas.
- Checked data types and missing values.
- Examined duplicate records.
- Prepared daily demand time series.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand historical delivery demand.

Key activities:

- Daily demand trend analysis.
- Monthly demand analysis.
- Regional demand comparison.
- Identification of weekly fluctuations.
- Analysis of demand growth and variations.

### 3. Demand Forecasting

Two forecasting models were developed and compared.

**Seasonal Naive Model**

Uses the previous week's demand for the corresponding weekday as the forecast.

**Holt-Winters Model**

Uses historical demand trends and weekly seasonal patterns to generate predictions.

The last 90 days of historical data were reserved for model evaluation.

### 4. Model Evaluation

Forecasting accuracy was evaluated using:

- **MAPE (Mean Absolute Percentage Error):** Measures average absolute percentage forecasting error.
- **RMSE (Root Mean Squared Error):** Measures the magnitude of prediction errors, with larger errors receiving greater weight.

#### Overall Model Comparison

| Model | MAPE | RMSE |
|---|---:|---:|
| Seasonal Naive | 9.47% | 141.17 |
| Holt-Winters | 13.33% | 182.37 |

**Selected Overall Model:** Seasonal Naive.

The Seasonal Naive model achieved lower MAPE and RMSE in the overall validation comparison.

#### Regional Model Selection

| Region | Selected Model | MAPE |
|---|---|---:|
| Central | Seasonal Naive | 12.20% |
| East | Holt-Winters | 13.08% |
| North | Holt-Winters | 14.92% |
| South | Holt-Winters | 12.91% |
| West | Seasonal Naive | 16.38% |

Different forecasting models performed better across different regions. Therefore, region-specific model selection was implemented.

### 5. Regional Demand Forecasting

The project generated separate daily forecasts for all five delivery regions.

**Forecast Period:** January 1 – March 31, 2027.

The regional forecast includes:

- Daily demand predictions.
- Monthly demand summaries.
- Regional forecast comparison.
- Demand visualization.

### 6. Staffing Planning

Staffing requirements were estimated using forecasted daily orders.

Planning assumptions:

- Each delivery employee handles 24 orders per day.
- A 15% additional staffing buffer is maintained.

Formula:

Required Staff = Ceiling (Forecasted Orders × 1.15 / 24)

The project calculates average and peak daily staffing requirements for each region.

### 7. Inventory Planning

Packaging inventory requirements were estimated using forecasted orders.

Planning assumptions:

- One packaging unit per order.
- 15% additional safety stock.

Formula:

Total Inventory Required = Forecasted Orders + Safety Stock

The inventory plan includes regional packaging requirements and monthly inventory planning.

## Key Business Findings

Based on the generated January–March 2027 forecasts:

| Region | Forecasted Orders | Average Daily Staff | Peak Daily Staff | Inventory Required |
|---|---:|---:|---:|---:|
| Central | 16,703 | 9.4 | 11 | 19,209 |
| East | 16,000 | 9.0 | 11 | 18,400 |
| North | 21,056 | 11.9 | 14 | 24,215 |
| South | 19,757 | 11.0 | 13 | 22,721 |
| West | 23,519 | 13.0 | 18 | 27,047 |
| **Total** | **97,035** | — | — | **111,592** |

### Business Recommendations

1. Prioritize staffing capacity in West because it has the highest forecast demand.
2. Maintain additional delivery capacity in North and South.
3. Allocate packaging materials according to regional forecast demand.
4. Maintain a 15% inventory safety stock buffer.
5. Monitor forecasting errors regularly, particularly in North and West.
6. Review actual delivery volumes and update forecasts periodically.

## Project Folder Structure

```text
Demand-Forecast-Logistics/
│
├── data/
│   └── logistics_demand_synthetic_2024_2026.csv
│
├── notebooks/
│   └── demand_forecasting.ipynb
│
├── outputs/
│   ├── model_comparison.csv
│   ├── 90_day_demand_forecast.csv
│   ├── 90_day_forecast_graph.png
│   ├── actual_vs_predicted.csv
│   ├── regional_model_comparison.csv
│   ├── regional_90_day_forecast.csv
│   ├── regional_demand_forecast.png
│   ├── monthly_regional_forecast.csv
│   ├── regional_staffing_summary.csv
│   ├── daily_staffing_requirements.csv
│   ├── regional_staffing_requirements.png
│   ├── regional_inventory_requirements.csv
│   ├── monthly_inventory_plan.csv
│   ├── regional_inventory_requirements.png
│   ├── final_regional_business_plan.csv
│   ├── overall_jan_mar_2027_forecast.csv
│   └── verified_business_plan.csv
│
├── README.md
└── requirements.txt
```

## Installation and Execution

### 1. Clone or Download the Project

Open the project folder in Visual Studio Code.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter ipykernel
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Alternatively, open the `.ipynb` file directly in VS Code and select the `.venv` kernel.

### 6. Execute the Notebook

Run the notebook cells sequentially to reproduce the data analysis, forecasting, model evaluation, staffing calculations and inventory planning.

## Limitations and Assumptions

- The dataset is synthetically generated and does not represent real company records.
- Forecasting accuracy may differ when applied to actual logistics data.
- Staffing estimates assume 24 orders handled per employee per day.
- Inventory planning assumes one packaging unit per order.
- Staffing and inventory calculations include a 15% safety buffer.
- Actual workforce availability, warehouse stock, supplier lead times and operational costs were not included.
- Forecasting models use historical demand patterns and may not fully capture unexpected disruptions or sudden changes in demand.

## Deliverables

The project produces the following internship deliverables:

1. Demand forecasting models with time-based validation.
2. Model evaluation using MAPE and RMSE.
3. Overall and regional 90-day demand forecasts.
4. Regional staffing requirement estimates.
5. Regional packaging inventory recommendations.
6. Business planning outputs and visualizations.

## Conclusion

The Demand Forecast – Logistics project demonstrates how historical delivery data can be used to forecast future demand and support operational planning.

By comparing forecasting models, evaluating prediction errors, and estimating staffing and packaging inventory requirements, the project provides a structured approach to improving regional resource allocation and preparing for future delivery demand.

The analysis and recommendations are intended as an educational planning framework and should be recalibrated using actual company data before operational implementation.

---

**Project:** Demand Forecast – Logistics  
**Stage:** Stage 4 – Insights & Forecasting  
**Forecast Horizon:** January–March 2027  
**Tools:** Python, Pandas, NumPy, Scikit-learn, Statsmodels and Jupyter Notebook
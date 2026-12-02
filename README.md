# 🚢 Cruise Market Analysis

Exploratory Data Analysis of the cruise market, focusing on pricing patterns, company comparisons, seasonal trends, regional differences, and market segmentation.

## 📌 Project Overview

This project explores the cruise market to understand how cruise prices vary across companies, regions, seasons, and trip characteristics.

The analysis combines data exploration, statistical analysis, visualization, and predictive modeling to uncover pricing patterns and support data-driven insights.

## 🎯 Objectives

- Analyze cruise price distribution and market segments.
- Compare average and median prices across cruise companies.
- Explore seasonal and monthly pricing patterns.
- Investigate regional differences in cruise pricing.
- Analyze relationships between pricing and trip characteristics.
- Explore correlations between numerical variables.
- Apply machine learning models to explore price prediction.
- Build interactive dashboard visualizations.

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** — data manipulation and analysis
- **NumPy** — numerical computations
- **Matplotlib & Seaborn** — data visualization
- **Scikit-learn** — machine learning
- **Jupyter Notebook** — exploratory analysis
- **Tableau** — interactive dashboard development

## 📊 Visualizations

The project includes a variety of visualizations to explore the market from different perspectives.

### Price Distribution & Market Segmentation

![Price Distribution](visuals/price_distribution.png)

![Price per Night Distribution](visuals/price_per_night_distribution.png)

![Pricing Market Entry Points](visuals/pricing_market_entry_points.png)

![Price Segment and Region](visuals/price_segment_and_region_donut_charts.png)

![Region Segment Treemap](visuals/region_segment_treemap.png)

### Company Comparison

![Company Average and Median Price](visuals/company_average_median_price.png)

### Seasonal & Monthly Trends

![Monthly Seasonal Price Trend](visuals/monthly_seasonal_price_trend.png)

![Price per Night by Season](visuals/price_per_night_by_season_boxplot.png)

### Regional Analysis

![Price per Night by Region](visuals/price_per_night_by_region_violin.png)

### Relationships & Correlations

![Correlation Heatmap](visuals/feature_correlation_heatmap.png)

![Initial Correlation Heatmap](visuals/correlation_heatmap_initial.png)

![Price Duration Scatter](visuals/price_duration_scatter.png)

![Pairplot Key Variables](visuals/pairplot_key_variables.png)

### Exploratory Data Analysis Overview

![EDA Summary Dashboard](visuals/eda_summary_dashboard.png)

### Machine Learning

![Actual vs Predicted Models](visuals/actual_vs_predicted_models.png)

![Random Forest Feature Importance](visuals/random_forest_feature_importance.png)

## 🤖 Machine Learning

Machine learning analysis was included to explore price prediction and evaluate model performance.

The project includes:

- Actual vs. predicted price comparisons
- Model evaluation visualizations
- Random Forest feature importance analysis

## 📋 Data

- **Source:** cruise listings scraped from center.cruises (sea cruises, departures from April 2026 to April 2027).
- **One row** is one cruise offer: name and route, ship, company, price, duration, dates, and engineered features (price per night, season, region, price segment).
- **Size:** 5,053 cruises from 9 companies and 32 columns.

## ⚠️ Limitations

- **Prices of €1,000 and more were parsed incorrectly.** On the website, prices are written with a space between thousands (for example "1 299 €"). The parsing code took only the digits before the first space, so a price of 1,299 € became 1 €. As a result:
  - cruises priced from 1,000 to 10,999 € were removed by the filter `price > 10` and are missing from the data;
  - 139 cruises priced at 11,000 € or more were kept with wrong prices of 11–99 €, mostly from luxury companies (Azamara, The Ritz-Carlton Yacht Collection, Oceania).
  
  The analysis is therefore reliable only for **cruises under €1,000** (4,914 offers). Conclusions about luxury companies and the most expensive segment should not be used. The fix is to keep all digits (`str.replace(r'\D', '', regex=True)`) and collect the data again; the original price text was not saved, so the current dataset cannot be corrected.
- **The machine learning results are overstated.** The features `avg_price_by_company`, `avg_price_by_season` and `avg_price_by_region` were calculated from the price on the whole dataset, including the test set, so information about the target leaked into the model. These averages should be calculated on the training set only.

## 📁 Project Structure

```text
cruise-market-analysis/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── cruise_market_dataset.csv
│   └── powerBI_dataset.csv
│
├── notebooks/
│   ├── cruise_market_analysis.ipynb
│   └── powerBI_code.ipynb
│
├── dashboard/
│   ├── cruise_market_dashboard.twb
│   └── powerBI_dashboard.twb
│
├── reports/
│   ├── analysis_report.pdf
│   ├── powerBI_report.pdf
│   ├── project_presentation.pdf
│   └── powerBI_presentation.pdf
│
└── visuals/
    ├── price_distribution.png
    ├── company_average_median_price.png
    ├── monthly_seasonal_price_trend.png
    └── ...
```

## 🚀 How to Explore the Project

### 1. Clone the repository

```bash
git clone https://github.com/danabelgibek/cruise-market-analysis.git
```

### 2. Navigate to the project directory

```bash
cd cruise-market-analysis
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Explore the notebooks

Open the notebooks in Jupyter Notebook or JupyterLab:

```bash
jupyter notebook
```

Navigate to the `notebooks/` folder to explore the analysis.

### 5. Explore the dashboard

Open the Tableau workbook located in the `dashboard/` folder using Tableau Desktop or Tableau Public, depending on workbook compatibility.

## 📈 Key Areas of Analysis

- Cruise pricing distribution
- Pricing differences between cruise companies
- Seasonal and monthly trends
- Regional price comparison
- Market segmentation
- Correlation analysis
- Price and trip duration relationships
- Machine learning model performance
- Feature importance

## 📂 Project Deliverables

- Jupyter notebooks containing the analysis
- Dataset files
- Tableau dashboards
- PDF analytical reports
- Project presentations
- Data visualization gallery

## 👩‍💻 Team

This was a team project. **My role (Dana Belgibek): feature engineering.**

- **Date features:** departure month, day of week, weekend flag (`is_weekend`), season (Winter, Spring, Summer, Autumn) and cyclic month features (sine and cosine), so that a model knows December and January are close in time.
- **Price per night** (total price divided by the number of nights), which makes cruises of different lengths comparable.
- **Price segment** based on price per night: Budget (under €100), Mid-range (€100–250) and Luxury (above €250).

Data Analytics Project | Cruise Market Analysis

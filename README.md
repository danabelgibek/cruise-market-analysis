# Cruise Market Analysis

Exploratory data analysis of cruise pricing, cruise companies, destinations, regions, and seasonal trends, with a Tableau dashboard and project report/presentation.

## Project contents

```text
cruise-market-analysis/
├── data/
│   └── cruise_market_dataset.csv
├── dashboard/
│   └── cruise_market_dashboard.twb
├── notebooks/
│   └── cruise_market_analysis.ipynb
├── reports/
│   ├── analysis_report.pdf
│   └── project_presentation.pdf
├── visuals/                 # Exported EDA charts and model results
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The included dataset has **5,053 rows and 32 columns**. It contains cruise listings and engineered features, including company, ship, price, duration, dates, destinations, price per night, season, region, company segment, and encoded variables.

The CSV is a prepared analysis dataset; the notebook also documents data collection, cleaning, feature engineering, exploratory analysis, hypothesis testing/time-series analysis, and machine-learning sections.

## Files

- **Notebook:** analysis workflow and code.
- **Dataset:** prepared CSV used by the analysis/dashboard.
- **Dashboard:** Tableau workbook (`.twb`).
- **Report:** written project report in PDF.
- **Presentation:** slides in PDF.


## Visualizations

The project includes a chart gallery with visualizations exported directly from the analysis notebook. It covers price distributions, company and seasonal comparisons, regional analysis, relationships between variables, a summary dashboard, and machine-learning model evaluation.

### Exploratory Data Analysis

| Visualization | What it explores |
|---|---|
| [Price Distribution](visuals/price_distribution.png) | Distribution and shape of cruise prices |
| [Pricing Market Entry Points](visuals/pricing_market_entry_points.png) | Price ranges and the dominant market segment |
| [Price per Night Distribution](visuals/price_per_night_distribution.png) | Distribution of normalized cruise prices |
| [Company Comparison](visuals/company_average_median_price.png) | Average vs. median price per night by company |
| [Seasonal Boxplot](visuals/price_per_night_by_season_boxplot.png) | Seasonal price distributions and outliers |
| [Correlation Heatmap](visuals/feature_correlation_heatmap.png) | Relationships among numerical features |
| [Monthly Price Trend](visuals/monthly_seasonal_price_trend.png) | Monthly pricing cycle and seasonal patterns |
| [Regional Violin Plot](visuals/price_per_night_by_region_violin.png) | Price distribution across regions |
| [Segment & Region Donuts](visuals/price_segment_and_region_donut_charts.png) | Composition of price segments and regions |
| [Price vs. Duration Scatter](visuals/price_duration_scatter.png) | Relationship between cruise duration and price per night |
| [Pairplot](visuals/pairplot_key_variables.png) | Pairwise relationships between selected numeric variables |
| [Region × Segment Treemap](visuals/region_segment_treemap.png) | Market composition across region and price segment |
| [EDA Summary Dashboard](visuals/eda_summary_dashboard.png) | Multiple key EDA views in one figure |

### Machine Learning

| Visualization | What it explores |
|---|---|
| [Actual vs. Predicted](visuals/actual_vs_predicted_models.png) | Regression model prediction performance |
| [Random Forest Feature Importance](visuals/random_forest_feature_importance.png) | Features contributing to the Random Forest model |

> The images are static exports for convenient viewing on GitHub. The notebook contains the code and, where available, interactive visualizations.

## How to run

1. Clone or download this repository.
2. Create a Python environment (Python 3.10+ recommended).
3. Install packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `notebooks/cruise_market_analysis.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
5. If using the notebook's scraping/translation sections, review the source website and the intermediate-file paths first. Those sections were originally written in a Colab-style workflow and may need path adjustments to run locally.
6. Open `dashboard/cruise_market_dashboard.twb` with Tableau Desktop. If Tableau asks to reconnect the data, select `data/cruise_market_dataset.csv`.

## Analysis topics

- Cruise price and price-per-night comparisons
- Company, ship, region, and season analysis
- Data cleaning and feature engineering
- Exploratory data analysis and visualizations
- Hypothesis testing and time-series analysis
- Machine-learning experiments

## Notes

- The dataset is included as a project snapshot for reproducibility and convenience.
- The notebook's web-scraping code depends on the availability and structure of the source website and may not work unchanged in the future.
- No claim is made that prices represent current live offers.


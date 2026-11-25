# 🚢 Cruise Market Analysis

**An Exploratory Data Analysis of Cruise Market Pricing, Companies, Regions, and Seasonal Trends.**

This project explores cruise market data collected from the Center Cruises website. It focuses on understanding pricing patterns, comparing cruise companies, exploring regional differences, and identifying seasonal trends through data analysis and visualization.

## 📌 Project Overview

The project follows an end-to-end data analytics workflow, including web scraping, data cleaning, feature engineering, exploratory data analysis, statistical analysis, and visualization.

### Project Objectives

- Collect cruise offer data through web scraping.
- Clean and preprocess raw datasets.
- Analyze pricing differences across cruise companies and regions.
- Explore seasonal and monthly pricing trends.
- Create meaningful features for deeper analysis.
- Identify relationships between numerical variables.
- Communicate findings through data visualizations.

## 📊 Dataset Overview

| Metric | Value |
|---|---:|
| Initial records | ~20,000 |
| Duplicate records detected | 11,457 |
| Final dataset | 5,306 |
| Features | 47 |

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Web Scraping | Requests, BeautifulSoup |
| Visualization | Matplotlib, Seaborn, Plotly |
| Statistical Analysis | SciPy |
| Data Preprocessing | Scikit-learn |
| Environment | Jupyter Notebook |

## 📈 Data Visualizations

The project includes several visualizations to explore cruise market pricing and relationships between different variables.

### 1. Average Price per Night by Company

![Average Price per Night by Company](average_price_per_night_by_company.png)

Comparison of average cruise prices per night across different cruise companies.

### 2. Correlation Heatmap

![Correlation Heatmap](correlation_heatmap.png)

A correlation heatmap used to explore relationships between numerical features in the dataset.

### 3. Monthly Price Cycle

![Monthly Price Cycle](monthly_price_cycle.png)

Visualization of monthly cruise pricing patterns and potential seasonal variations.

### 4. Price per Night by Season

![Price per Night by Season](price_per_night_by_season.png)

Comparison of cruise prices per night across different seasons.

## ⚙️ Project Workflow

**1. Data Collection**
- Extracting cruise offer information using Requests and BeautifulSoup.
- Collecting pricing, company, destination, and cruise-related attributes.

**2. Data Cleaning**
- Handling missing values and duplicates.
- Converting dates, prices, and duration columns.
- Translating text fields.
- Preparing structured data for analysis.

**3. Feature Engineering**
- Price per night.
- Price segments.
- Departure month and day of the week.
- Season.
- Number of ports.
- Geographic regions.
- Company and ship-related features.

**4. Exploratory Data Analysis**
- Company-level price comparisons.
- Regional pricing patterns.
- Monthly and seasonal trends.
- Price distributions.
- Correlations between numerical variables.

**5. Visualization**
- Static visualizations using Matplotlib and Seaborn.
- Interactive visualizations using Plotly.

## 🔍 Key Research Questions

- How do cruise prices differ between companies?
- Are there noticeable seasonal pricing patterns?
- How does cruise pricing change throughout the year?
- Which numerical variables show stronger correlations?
- How does cruise duration relate to price per night?

## 📁 Repository Structure

```text
cruise-market-analysis/
│
├── README.md
├── cruise_market_analysis.ipynb
│
├── average_price_per_night_by_company.png
├── correlation_heatmap.png
├── monthly_price_cycle.png
└── price_per_night_by_season.png
```

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/danabelgibek/cruise-market-analysis.git
cd cruise-market-analysis
```

Install the required libraries:

```bash
pip install pandas numpy requests beautifulsoup4 matplotlib seaborn plotly scikit-learn scipy deep-translator
```

Open `cruise_market_analysis.ipynb` using Jupyter Notebook or Google Colab.

**Note:** The original data collection process depends on the source website. Website structure and availability may change, and some intermediate CSV files may be required to reproduce the complete analysis.

## ⚠️ Limitations

- The dataset represents collected website offers, not the entire cruise industry.
- Regional classifications rely on keyword matching.
- Price comparisons depend on consistent currency and price definitions.
- The analysis is descriptive and does not establish causal relationships.

## 👩‍💻 Author

**Dana Belgibek**  
Data Science Student | SDU University

[GitHub](https://github.com/danabelgibek)

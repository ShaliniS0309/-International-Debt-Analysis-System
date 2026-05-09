# 🌍 International Debt Analysis System

## 📌 Project Overview
This project provides a comprehensive analysis of international debt data from the World Bank using Python, SQL, and Power BI. The analysis covers country-wise debt distribution, debt indicators, income group analysis, regional analysis, and trend identification.

## 🎯 Problem Statement
Global financial institutions generate vast amounts of debt data stored in raw CSV formats. This project transforms raw data into a structured, analyzable format through data cleaning, preprocessing, EDA, SQL storage, and interactive visualization.

## 🛠️ Technologies Used
- **Python** - Data processing and analysis
- **Pandas, NumPy** - Data manipulation
- **Matplotlib, Seaborn** - Visualization
- **MySQL/SQLite** - Database storage
- **Power BI** - Interactive dashboard
- **Jupyter Notebook** - Development environment

## 📊 Dataset Information
- **Source:** World Bank International Debt Statistics
- **Files:** 5 CSV files (62,983+ records)
- **Time Period:** 2000 - 2032
- **Countries:** 134
- **Debt Indicators:** 575

## 🔧 Project Structure
International-Debt-Analysis/
├── International_Debt_Analysis.ipynb # Main Jupyter notebook
├── IDS_ALLCountries_Data.csv # Main debt data
├── Country-Series - Metadata.csv # Country-indicator mapping
├── IDS_CountryMetaData.csv # Country details
├── IDS_SeriesMetaData.csv # Indicator definitions
├── IDS_FootNoteMetaData.csv # Data footnotes
├── debt_database.db # SQLite database
├── powerbi_exports/ # CSV files for Power BI
│ ├── 01_country_summary.csv
│ ├── 02_yearly_trend.csv
│ ├── 03_top10_countries.csv
│ ├── 04_debt_by_income.csv
│ ├── 05_debt_by_region.csv
│ └── 06_top_indicators.csv
└── README.md

## 📈 Key Findings
| Metric | Value |
|--------|-------|
| Total Global Debt | $656.99 Trillion |
| Countries Analyzed | 134 |
| Debt Indicators | 575 |
| Highest Debt Year | 2024 ($46.93T) |
| Highest Debt Region | East Asia & Pacific ($44.59T) |
| Top Debt Indicator | GNI (US$) - $2,634.97T |

## 🔍 30 SQL Queries Completed
- **Basic (10):** Country names, counts, debt stats
- **Intermediate (10):** Total debt per country, top 10, averages
- **Advanced (10):** Percentage contributions, window functions, categorization

## 📊 Power BI Dashboard
The dashboard includes:
- 4 KPI Cards (Total Global Debt, Countries Analyzed, Avg Debt per Country, Latest Year)
- Line Chart (Global Debt Trend)
- Bar Chart (Top 10 Highest Debt)
- Table (Lowest Debt Countries)
- Pie Chart (Debt by Income Group)
- Bar Chart (Debt by Region)
- Table (Top Debt Indicators)
- Year/Region/Income Slicers

## 🚀 How to Run
1. Clone the repository
2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn plotly sqlalchemy mysql-connector-python
```
3.Run the Jupyter notebook

4.Open Power BI and import CSV files from powerbi_exports/ folder

## ⭐ Key Insights
Global debt has been steadily increasing from 2000 to 2024

Upper Middle Income countries hold the largest debt share

East Asia & Pacific region has the highest regional debt

External debt stocks total is the most significant indicator

High correlation between debt rankings across consecutive years



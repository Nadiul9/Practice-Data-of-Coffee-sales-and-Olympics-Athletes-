# Coffee Sales & Olympics Athletes Data Analysis

A Python data analysis project exploring coffee sales data and Olympic athlete data using Pandas and Matplotlib.

## Project Overview

This project demonstrates practical data analysis skills including:

- Loading CSV datasets with Pandas
- Exploring and inspecting datasets
- Checking missing values
- Data cleaning and processing
- Grouping and aggregating data
- Analyzing coffee sales
- Analyzing Olympic athlete data
- Creating data visualizations with Matplotlib
- Exporting processed datasets and analysis results

## Datasets

### Coffee Sales
The coffee dataset contains:
- Day
- Coffee Type
- Units Sold

### Olympics Athletes
The athlete dataset contains information such as:
- Athlete ID
- Name
- Birth date
- Birth city
- Birth region
- Birth country
- Height
- Weight

## Coffee Sales Analysis

The analysis calculates:

- Total units sold by coffee type
- Average, minimum, and maximum sales
- Daily coffee sales
- Comparison between Espresso and Latte sales

## Olympics Athlete Analysis

The Olympics analysis includes:

- Dataset inspection
- Missing-value analysis
- Basic data cleaning
- Athlete birth-country analysis
- Top 10 countries by number of athletes

## Visualizations

### Coffee Units Sold by Day

![Coffee Sales by Day](output/coffee_sales_by_day.png)

### Total Sales by Coffee Type

![Coffee Sales by Type](output/coffee_sales_by_type.png)

### Top 10 Athlete Birth Countries

![Top Athlete Countries](output/top_athlete_countries.png)

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Project Structure

```text
data/
├── raw/
│   ├── coffee.csv
│   └── bios.csv
└── processed/
    ├── bios_clean.csv
    ├── coffee_summary.csv
    ├── daily_coffee_sales.csv
    └── top_athlete_countries.csv

output/
├── coffee_sales_by_day.png
├── coffee_sales_by_type.png
└── top_athlete_countries.png

Coffee and Olympics data analytics.ipynb
README.md
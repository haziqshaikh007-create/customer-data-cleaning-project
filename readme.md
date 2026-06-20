# Sales Data Cleaning & Analysis Project

## Overview

This project focuses on cleaning, transforming, and analyzing a real-world sales dataset using Python. The dataset contained inconsistencies, formatting issues, duplicate records, and missing values that required preprocessing before meaningful analysis could be performed.

Using Pandas, NumPy, Matplotlib, Seaborn, and Plotly, the raw data was converted into a structured format and analyzed to uncover sales trends, customer insights, and product performance.

---

## Objectives

* Clean and preprocess raw sales data
* Improve data consistency and quality
* Explore customer and sales trends
* Identify best-selling products and periods
* Create insightful visualizations for business decision-making

---

## Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

---

## Data Cleaning Process

The following preprocessing steps were performed:

### Data Quality Checks

* Checked for duplicate records
* Identified missing values
* Examined inconsistent formatting
* Validated column data types

### Data Transformation

* Formatted date columns for time-series analysis
* Standardized inconsistent text values
* Capitalized uneven string entries
* Created custom functions for customer filtering
* Prepared data for visualization and trend analysis

### Missing Values

Several columns contained missing values. These values were retained where removal or imputation could potentially distort the dataset and was not necessary for the objectives of the analysis.

---

## Exploratory Data Analysis

The cleaned dataset was analyzed to answer several business-related questions.

### Sales Timeline Analysis

* Examined sales trends over time
* Identified patterns and fluctuations in sales activity

### Customer Analysis

* Created a custom function to identify customers whose names begin with the letter "A"
* Explored customer-related trends within the dataset

### Product Performance

* Identified the most sold products
* Compared product popularity across categories

### Monthly Sales Analysis

* Determined the best-performing sales months
* Analyzed seasonal trends in customer purchases

### Yearly Sales Analysis

* Calculated total sales for each year
* Compared yearly business performance

---

## Visualizations

Interactive and static visualizations were created using:

### Seaborn

* Product sales comparisons
* Monthly sales trends
* Yearly performance charts

### Matplotlib

* Time-series visualizations
* Sales distribution analysis

### Plotly

* Interactive dashboards
* Dynamic sales trend exploration

---

## Key Insights

* Converted data to Excel form as well
* Identified the highest-selling products
* Determined peak sales months
* Revealed yearly sales growth patterns
* Improved dataset consistency and reliability
* Produced an analysis-ready dataset suitable for further business intelligence tasks

---

## Project Structure

```text
project/
│
├── data/
│   ├── messy_sales_dataset.csv
│   └── messy_sales_dataset.xlsx
│
├── notebooks/
│   └── sales_analysis.ipynb
│
├── images/
│   ├── Before.png
|   ├── After.png
│   ├── best_selling_products.png
│   ├── monthly_sales.png
│   ├── Most expensive Products.png
│   ├── Product Most sold.png
|   └── yearly_sales.png
|
└── README.md
```

## Conclusion

This project demonstrates practical data cleaning, preprocessing, exploratory data analysis, and visualization techniques commonly used in real-world data analytics workflows. The final dataset was transformed from a messy raw format into a structured and analysis-ready resource capable of generating meaningful business insights.

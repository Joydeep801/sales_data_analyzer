# Sales Data Analyzer 📊

## Project Overview

The **Sales Data Analyzer** is a Python-based data analysis project designed to explore sales data, identify product performance patterns, and generate meaningful business insights.

The project uses Python, Pandas, and Matplotlib to clean, analyze, summarize, and visualize sales information.

The main objective is to understand sales performance and support data-driven business decision-making.

## Technologies Used

- **Python** – Core programming language.
- **Pandas** – Data manipulation, cleaning, grouping, and aggregation.
- **Matplotlib** – Data visualization.
- **Google Colab** – Development environment.
- **GitHub** – Project hosting and version control.

## Dataset Information

The project uses a CSV dataset containing sales information.

### Dataset Columns

| Column | Description |
|---|---|
| `product` | Name of the product |
| `quantity` | Quantity sold |
| `prices` | Selling price per unit |
| `Revenue` | Calculated revenue |

Revenue is calculated using:

`Revenue = Quantity × Selling Price`

## Work Completed So Far

### 1. Data Loading and Inspection

- Imported the dataset using Pandas.
- Examined the first few rows using `head()`.
- Checked dataset dimensions using `shape`.
- Inspected column names and data types.
- Generated statistical summaries using `describe()`.

### 2. Data Cleaning and Validation

- Checked for missing values using `isnull()`.
- Identified duplicate records using `duplicated()`.
- Investigated potential outliers using the IQR (Interquartile Range) method.

### 3. Sales Analysis

- Calculated total revenue.
- Grouped sales by product.
- Calculated total quantity sold per product.
- Calculated average selling price.
- Identified top-performing products by revenue and quantity.
- Calculated product-wise revenue contribution percentages.

### 4. Data Aggregation and Summarization

- Used `groupby()` for product-level analysis.
- Used `agg()` for multiple aggregations.
- Created product summary tables.
- Explored Pandas `pivot_table()`.

### 5. Data Visualization

Created charts using Matplotlib:

- Vertical bar chart for product revenue.
- Vertical bar chart for product quantity.
- Pie chart for revenue contribution by product.
- Horizontal bar chart for product revenue.

## Initial Business Insights

Based on the current analysis:

- Headphones generated the highest total revenue.
- Laptops had the highest average selling price.
- The product selling the highest quantity does not necessarily generate the highest revenue.

These findings demonstrate how sales volume and selling price influence overall revenue.


## Future Improvements

This project is currently under development.

Planned improvements include:

- Deeper business insight generation.
- Additional statistical analysis.
- Advanced data visualizations.
- Improved project organization.
- A final sales analysis report.
- Better documentation and testing.

## Current Project Status

**In Progress — Day 4 Completed**

More features and analysis will be added as the project develops.

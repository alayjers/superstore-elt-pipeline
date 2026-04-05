# Superstore ETL Pipeline

## Overview
ETL (Extract, Transform, Load) pipeline that cleans and transforms Superstore sales data using Python and pandas.

## Tech Stack
- Python 3.x
- pandas
- NumPy

## ETL Process

### Extract
- Loaded 9,800 rows from Kaggle Superstore CSV
- Source: `superstore_sales.csv`

### Transform
All transformations performed in Python using pandas:

| Transformation | Method |
| :--- | :--- |
| Date conversion | `pd.to_datetime()` with dayfirst=True |
| Date feature extraction | `.dt.year`, `.dt.month`, `.dt.strftime()` |
| Missing value handling | `.dropna()` |
| Profit margin calculation | `(Profit / Sales) * 100` |
| High-value order flag | `Profit > 100` |
| Aggregations | `.groupby()` and `.agg()` |

### Load
- Exported cleaned data and summary tables to CSV files

## Output Files

| File | Description |
| :--- | :--- |
| `cleaned_superstore.csv` | Full cleaned dataset (9,800 rows) |
| `category_summary.csv` | Sales by product category |
| `region_summary.csv` | Sales by region |
| `segment_summary.csv` | Sales by customer segment |
| `monthly_trend.csv` | Monthly sales trends |
| `top_products.csv` | Top 10 selling products |

## Sample Output

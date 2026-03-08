# Walmart Store Sales - Exploratory Data Analysis

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Walmart Store Sales dataset. The analysis covers data cleaning, outlier detection and removal, feature engineering, and visualization of sales trends across multiple Walmart stores.

## Dataset

| File | Rows | Columns | Description |
|------|------|---------|-------------|
| `Walmart.csv` | 6,435 | 8 | Original raw dataset |
| `Walmart_Cleaned.csv` | 5,917 | 14 | Cleaned dataset with engineered features |

### Features

| Column | Description |
|--------|-------------|
| `Store` | Store number (categorical) |
| `Date` | Week of sales |
| `Weekly_Sales` | Sales for the given store in that week |
| `Holiday_Flag` | Whether the week includes a special holiday (1 = Yes, 0 = No) |
| `Temperature` | Average temperature in the region (°F) |
| `Fuel_Price` | Cost of fuel in the region |
| `CPI` | Consumer Price Index |
| `Unemployment` | Unemployment rate in the region |

### Engineered Features (in Cleaned Dataset)

`Day`, `Month`, `Year`, `Week`, `Day_Name`, `Month_Name` — extracted from the `Date` column.

## Analysis Workflow

The analysis is structured in the following steps inside `notebook.ipynb`:

### 1. Load & Explore Data
- Load `Walmart.csv` using pandas
- Inspect shape, data types, missing values, and summary statistics

### 2. Data Type Corrections & Feature Engineering
- Convert `Date` to datetime format
- Extract date components (Day, Month, Year, Week, Day Name, Month Name)
- Cast `Store` and `Holiday_Flag` as categorical types

### 3. Outlier Detection & Removal (IQR Method)
- Visualize outliers with box plots for numeric columns
- Remove outliers using the Interquartile Range (IQR) method on: `Weekly_Sales`, `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`
- Box plots after removal to verify cleaning
- Save cleaned data to `Walmart_Cleaned.csv`

### 4. Exploratory Data Analysis (Visualizations)
- **Weekly Sales Over Time** — Line plot of total weekly sales across all stores
- **Average Weekly Sales by Store** — Bar chart ranking stores by average sales
- **Monthly Sales Trend** — Bar chart of total sales by year-month
- **Holiday vs Non-Holiday Sales** — Box plot comparing sales distributions
- **Correlation Heatmap** — Heatmap of correlations between numeric features
- **Temperature vs Weekly Sales** — Scatter plot exploring relationship
- **Fuel Price & Unemployment Over Time** — Dual-axis time series plot
- **Distribution of Weekly Sales** — Histogram of sales values
- **Total Sales by Year** — Bar chart comparing annual totals

## Tech Stack

- **Python 3**
- **pandas** — Data manipulation
- **NumPy** — Numerical operations
- **Matplotlib** — Plotting
- **Seaborn** — Statistical visualizations

## How to Run

1. Ensure Python 3 and the required libraries are installed:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
2. Open `notebook.ipynb` in Jupyter Notebook or VS Code.
3. Run all cells sequentially.

## Project Structure

```
VFML_DA_01/
├── notebook.ipynb          # Main analysis notebook
├── Walmart.csv             # Original dataset (6,435 rows)
├── Walmart_Cleaned.csv     # Cleaned dataset (5,917 rows)
└── README.md               # Project documentation
```

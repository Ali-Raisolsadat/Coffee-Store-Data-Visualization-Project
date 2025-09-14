# Coffee Store Data Visualization Project

## Overview
This project analyzes sales data from a coffee store and provides a comprehensive set of visualizations to better understand purchasing patterns, revenue trends, and customer behavior. The goal is to extract actionable insights from the sales dataset and provide forecasts for future revenue.

---

## Features
- **Daily Revenue Analysis**: Time series plots showing revenue trends over time.
- **Forecasting**: SARIMA-based 7-day revenue forecast with 95% confidence intervals.
- **Drink Popularity**: Bar charts, pie charts, and treemaps illustrating sales frequency and contribution of each drink.
- **Temporal Analysis**: Visualizations of sales by time of day, weekday, and month.
- **Price Distribution**: Boxplots and histograms to explore purchase amounts for each drink.
- **Calendar Heatmap**: Daily sales visualized in a calendar format.
- **Hierarchical Views**: Sunburst charts showing revenue distribution by time of day and drink type.

---

## Dataset
The dataset contains detailed records of coffee purchases with the following columns:

| Column Name | Description |
| ----------- | ----------- |
| `card`      | Payment type or card ID |
| `money`     | Purchase amount |
| `coffee_name` | Name of the coffee drink |
| `time_of_day` | Time category (Morning, Afternoon, Night) |
| `weekday`   | Day of the week |
| `month_name` | Month of the year |
| `datetime`  | Timestamp of purchase |

> Note: The dataset spans from **March 1, 2024** to **March 23, 2025**.

---

## Visualizations
1. **Bar Charts**
   - Number of purchases per drink
   - Total revenue per drink
   - Sales distribution by weekday and month

2. **Pie Chart**
   - Proportion of total revenue by drink type

3. **Histogram**
   - Distribution of purchase amounts

4. **Boxplot**
   - Price distribution per drink

5. **Heatmaps**
   - Drink counts by time of day
   - Calendar heatmap of daily revenue

6. **Treemap**
   - Revenue contribution per drink

7. **Sunburst Chart**
   - Hierarchical revenue distribution (time of day → drink type)

8. **Time Series Analysis**
   - Daily revenue decomposition (trend, seasonal, residual)
   - 7-day SARIMA forecast with confidence intervals

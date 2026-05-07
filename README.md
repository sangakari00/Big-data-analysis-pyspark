# Big Data Analysis using PySpark

## Project Overview
This project performs big data analysis using PySpark on a sales dataset.

## Technologies Used
- Python
- PySpark
- Apache Spark
- Git & GitHub

## Dataset Columns
- SalesOrderNumber
- OrderDate
- ProductKey
- ResellerKey
- EmployeeKey
- SalesTerritoryKey
- Quantity
- Unit Price
- Sales
- Cost

## Analysis Performed
- Total Sales Analysis
- Total Cost Analysis
- Profit Calculation
- Monthly Sales Analysis
- Sales by Quantity
- Sales by Territory

## Key Insights

- Total Sales generated: approximately 77.5 million.
- Total Profit generated: approximately 1 million.
- Month 8 recorded the highest sales performance.
- Month 6 recorded the lowest sales performance.
- SalesTerritoryKey 4 generated the highest revenue among all territories.
- Quantity values 2 and 3 contributed the highest share of total sales.
- Most transactions were concentrated between Quantity 1 to 5.
- The dataset contains 57,851 rows with no missing values.
- PySpark successfully handled large-scale data processing efficiently.
- Data cleaning was performed by converting currency columns into numeric format.
- Profit was calculated dynamically using Sales minus Cost.
- Monthly aggregation analysis helped identify seasonal sales trends.
  
## Run the Project

```bash
python "data 1.py"

This project analyzes sample sales data using Python and Pandas in a Jupyter Notebook (or Google Colab). It demonstrates data loading, grouping, aggregation, and visualization techniques to derive insights on revenue by product category and region. The dataset is a simulated CSV with 100 records covering dates, products, quantities, prices, regions, and calculated revenues.
Objectives

Load and explore a CSV dataset using Pandas.
Perform aggregations (e.g., groupby and sum) to compute total revenues.
Generate charts (bar and line plots) for visualization.
Extract key business insights from the analysis.

Tools & Technologies

Python (3.x)
Pandas (for data manipulation)
Matplotlib (for plotting)
Jupyter Notebook or Google Colab (for interactive execution)
NumPy (for data generation in sample)

Dataset

File: sample_sales_data.csv (generated in the notebook; 100 rows, 6 columns)
Columns:
Date: Sales date (datetime)
Product_Category: Category (e.g., Electronics, Clothing)
Quantity: Units sold (int)
Unit_Price: Price per unit (float)
Region: Sales region (e.g., North, South)
Revenue: Total revenue (Quantity * Unit_Price, float)

Sample rows:DateProduct_CategoryQuantityUnit_PriceRegionRevenue2024-01-01Electronics5140.43West702.172024-01-02Books374.49East223.48
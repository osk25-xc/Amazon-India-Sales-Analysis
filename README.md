# Amazon India Sales Analysis (2022)

An exploratory data analysis (EDA) project using a seller-level Amazon India order report for 2022. The project explores order status, product categories, fulfilment methods, state-wise performance, and monthly sales trends.

> **Dataset note:** This is a third-party seller-level order report. It is not Amazon's internal or company-wide sales database.

## Project Overview

| Item | Details |
|---|---|
| Dataset records | 128,975 |
| Original columns | 24 |
| Columns after cleaning | 23 |
| Period covered | 2022 |
| Tools | Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook |

## Objectives

- Clean and prepare the raw order data for analysis.
- Understand order status and fulfilment patterns.
- Identify popular product categories.
- Compare order volume and sales across states.
- Explore monthly sales trends.
- Communicate findings through charts and visualizations.

## Data Cleaning

- Loaded the CSV dataset using Pandas.
- Removed the unnecessary `Unnamed: 22` column.
- Converted the `Date` column into datetime format.
- Checked missing values and reviewed the dataset structure.

## Analysis Performed

- Order status distribution
- Product category distribution
- Amazon vs. Merchant fulfilment
- Sales channel distribution
- Quantity distribution
- State-wise order counts
- State-wise sales
- Monthly sales trend

## Key Findings

- The dataset contains **128,975 order records** from 2022.
- **Maharashtra** recorded the highest order count (**22,260**) and the highest sales (approximately **₹1.33 crore**) among the states reviewed.
- Amazon fulfilment represented approximately **69.55%** of records; Merchant fulfilment represented **30.45%**.
- Amazon.in was the sales channel for approximately **99.9%** of records.
- **Set** and **Kurta** were the two largest categories by record count.
- **April 2022** had the highest monthly sales in the monthly summary.

## Project Files

The ZIP archive in this repository contains the project notebook, dataset files, and visualizations:

- `Amazon_Sales_Analysis.ipynb` — Jupyter Notebook with the analysis
- `Amazon_Sale_Report.csv` — Original dataset
- `Amazon_Sales_Cleaned.csv` — Cleaned dataset
- `images/` — Exported charts and visualizations

## How to Run

1. Download and extract the project ZIP archive.
2. Install the required Python libraries:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Open `Amazon_Sales_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Make sure the CSV file path in the notebook matches your extracted folder.
5. Run the notebook cells in order.

## Skills Demonstrated

Python · Pandas · Data Cleaning · Exploratory Data Analysis · Data Visualization · Matplotlib · Seaborn · Jupyter Notebook

## Disclaimer

This project is created for learning and portfolio demonstration. The findings describe only the supplied dataset and should not be interpreted as official Amazon business performance.

# Customer Shopping Behavior Analysis

## Project Overview

An end-to-end data analytics project focused on understanding customer purchasing behavior, spending patterns, product preferences and revenue distribution using Python, MySQL and data visualization.

## Business Objectives

- Identify key revenue-generating products and categories.
- Analyze customer demographics and purchasing patterns.
- Evaluate subscription adoption and discount usage.
- Understand seasonal shopping behavior.
- Generate actionable insights for retail business decisions.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and transformation |
| MySQL | Database management and SQL analysis |
| SQLAlchemy | Python-MySQL integration |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and documentation |

## Dataset Overview

- Customer records: 3,900
- Original features: 18
- Features after transformation: 19
- Missing values after cleaning: 0
- Duplicate records: 0

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Customers | 3,900 |
| Total Revenue | $233,081 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75/5 |
| Subscription Rate | 27% |
| Discount Usage | 43% |

## Project Workflow

1. Data Collection and Understanding
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. MySQL Database Integration
5. SQL Business Analysis
6. Exploratory Data Analysis
7. Business Insights and Recommendations

## SQL Business Analysis

Solved 10 business questions using SQL concepts including:

- Aggregation Functions
- GROUP BY and ORDER BY
- Subqueries
- CASE WHEN
- Window Functions
- Customer Segmentation

## Exploratory Data Analysis

Developed 10 visualizations using Matplotlib and Seaborn:

1. Gender-wise Revenue
2. Revenue by Product Category
3. Purchase Amount Distribution
4. Customer Subscription Status
5. Customer Discount Usage
6. Revenue by Age Group
7. Top 10 Most Purchased Products
8. Purchase Amount by Shipping Type
9. Season-wise Revenue
10. Correlation Heatmap

## Key Business Insights

- Clothing is the highest revenue-generating category, contributing 44.73% of total revenue.
- Male customers contribute 67.74% of total revenue, partly reflecting their larger number in the dataset.
- Young Adults generate the highest revenue among age groups.
- Blouse, Pants and Jewelry lead product purchase counts.
- Only 27% of customers are subscribed.
- 43% of customers use promotional discounts.
- Fall generates the highest observed seasonal revenue.
- Numerical variables show negligible linear correlations with purchase amount.

## Business Recommendations

- Prioritize inventory availability for high-demand products.
- Improve customer subscription adoption through loyalty programs.
- Evaluate discount effectiveness using controlled promotional campaigns.
- Develop targeted customer engagement strategies.
- Optimize seasonal inventory planning.

## Repository Structure

    Customer-Shopping-Behavior-Analysis/
    ├── Customer_Shopping_Behavior_Analysis.ipynb
    ├── customer_shopping_behavior.csv
    ├── customer_analysis.sql
    ├── requirements.txt
    ├── README.md
    └── .gitignore

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

        pip install -r requirements.txt

3. Open the Jupyter Notebook.
4. Execute the data cleaning and visualization cells.
5. For optional MySQL integration, configure your local database and import the cleaned data.
6. Execute the SQL queries using MySQL Workbench.

## Limitations

Revenue represents observed purchase amounts rather than lifetime revenue or profit. The dataset does not include transaction dates or cost information. Findings are descriptive and do not establish causation.

## Conclusion

This project demonstrates practical skills in data cleaning, SQL querying, exploratory data analysis, data visualization and business insight generation to support data-driven retail decisions.

## Author

**Ayushi Shyam Wankhede**

MCA - Artificial Intelligence & Machine Learning

Data Analytics | Python | SQL | Business Intelligence

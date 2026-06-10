# Customer Segmentation and Purchasing Behavior Analysis

## Project Overview

Understanding customer behavior is essential for businesses seeking to improve customer retention, increase revenue, and optimize marketing efforts. This project analyzes customer demographics, income levels, and purchasing behavior to identify customer segments and uncover actionable business insights.

Using Python and Google Colab, customer data was cleaned, transformed, analyzed, and visualized to reveal spending patterns and distinguish between high-value, medium-value, and low-value customers.


## Business Problem

Businesses often struggle to identify which customers contribute the most value and how purchasing behavior differs across customer groups.

The objective of this project is to:

* Identify customer segments based on spending behavior.
* Analyze demographic and income characteristics.
* Understand purchasing patterns.
* Generate data-driven recommendations for business growth.


## Dataset Information

### Dataset Name

Customer Personality Analysis Dataset

### Dataset Source

Kaggle

### Dataset Size

* Records: 2,240
* Features: 29

### Key Features

| Feature          | Description                      |
| ---------------- | -------------------------------- |
| Income           | Customer yearly income           |
| Year_Birth       | Customer birth year              |
| Kidhome          | Number of children in household  |
| Teenhome         | Number of teenagers in household |
| Recency          | Days since last purchase         |
| MntWines         | Spending on wine products        |
| MntFruits        | Spending on fruits               |
| MntMeatProducts  | Spending on meat products        |
| MntFishProducts  | Spending on fish products        |
| MntSweetProducts | Spending on sweet products       |
| MntGoldProds     | Spending on gold products        |


## Tools and Technologies

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn


## Project Workflow

### 1. Data Collection

Imported customer personality dataset into Google Colab.

### 2. Data Cleaning

* Removed missing income values
* Checked for data inconsistencies
* Validated data quality

### 3. Feature Engineering

Created new variables:

* Age
* Children
* Total Spending
* Customer Segment

### 4. Exploratory Data Analysis

Analyzed:

* Customer demographics
* Income distribution
* Spending behavior
* Customer value segments

### 5. Customer Segmentation

Customers were segmented into:

* High Value Customers
* Medium Value Customers
* Low Value Customers

based on total spending patterns.

### 6. Data Visualization

Created visualizations to explore customer characteristics and spending behavior.

## Key Performance Indicators (KPIs)

The project focused on the following KPIs:

* Total Customers
* Average Income
* Average Customer Spending
* Customer Segment Distribution
* Average Spending per Segment
* Top Spending Customers

## Visualizations

### Customer Age Distribution

### Customer Income Distribution

### Customer Segment Distribution

### Average Spending by Customer Segment

### Top 10 Customers by Spending

### Age vs Total Spending


## Key Findings

### Customer Base is Predominantly Middle-Aged

Most customers fall between 45 and 70 years old, indicating a mature customer base with established purchasing power.

### Spending Varies Significantly Across Customers

Customer spending patterns vary widely, highlighting the importance of customer segmentation and personalized marketing strategies.

### High-Value Customers Drive Revenue

The high-value customer segment contributes substantially more revenue than medium- and low-value segments.

### Customer Segments are Evenly Distributed

The customer base contains balanced groups of low-, medium-, and high-value customers, providing opportunities for customer development and retention.

### Age has Limited Influence on Spending

Spending behavior appears to be driven more by customer value and purchasing habits than by age alone.

### Income Levels Vary Widely

Income distribution reveals a broad range of earning capacities, including a small number of high-income customers.

## Business Recommendations

### 1. Implement a Loyalty Program

Develop exclusive rewards and retention initiatives for high-value customers.

### 2. Target Medium-Value Customers

Create personalized campaigns designed to increase spending and move customers into the high-value segment.

### 3. Use Behavioral Marketing

Focus marketing efforts on purchasing behavior rather than demographic characteristics alone.

### 4. Offer Premium Products

Develop premium offerings tailored to higher-income customer groups.

### 5. Improve Customer Retention

Introduce targeted engagement strategies for customers with growth potential.


## Skills Demonstrated

* Data Cleaning
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Customer Analytics
* Customer Segmentation
* Data Visualization
* Business Intelligence
* Insight Generation
* Business Reporting

## Project Structure

customer-segmentation-analysis/

├── notebook/

│ └── Customer_Segmentation_Analysis.ipynb

├── visuals/

│ ├── age_distribution.png

│ ├── income_distribution.png

│ ├── customer_segment_distribution.png

│ ├── average_spending_by_segment.png

│ ├── top_customers.png

│ └── age_vs_spending.png

├── data/

│ └── marketing_campaign.csv

└── README.md


## Conclusion

This project demonstrates how customer analytics can be used to identify valuable customer segments, understand spending behavior, and support data-driven business decisions. The findings provide actionable insights that can help businesses improve customer retention, increase revenue, and optimize marketing strategies.


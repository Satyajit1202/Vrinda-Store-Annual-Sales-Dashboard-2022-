
# Vrinda Store Sales Analysis Dashboard

An interactive Microsoft Excel dashboard that analyses Vrinda Store's 2022 sales data. It helps understand sales trends, customer behaviour, product performance, sales channels and order statuses through visual charts, PivotTables and interactive dashboard elements.

## 1. Project Overview

This project transforms raw sales data into an interactive Excel dashboard that makes business performance easier to understand.

Instead of manually reviewing thousands of order records, users can explore important business information through charts, PivotTables and dashboard visuals.

The dashboard helps answer important business questions such as:

- How much sales amount was recorded during the year?
- Which months performed best and worst?
- Which product categories generated the highest sales?
- Which sales channels contributed the most?
- Which customer groups contributed more to sales?
- Which states generated the highest sales amount?
- What is the distribution of delivered, returned, cancelled and refunded orders?

## 2. Project Objectives

- Analyse overall sales performance.
- Identify monthly and quarterly sales trends.
- Compare sales across different product categories.
- Understand customer demographics based on gender and age groups.
- Analyse sales performance across different states.
- Compare sales channels and marketplaces.
- Understand order status distribution.
- Identify important business patterns and trends.
- Present business insights through an interactive Excel dashboard.

## 3. Dataset

The dataset contains **31,047 order-level records** covering the period from January 2022 to December 2022.

It includes customer information, product details, order information, sales channels and delivery locations.

| Column | Description |
|---|---|
| Order ID | Order reference number |
| Cust ID | Customer identification number |
| Gender | Customer gender |
| Age | Customer age |
| Age_Group | Customer age category |
| Date | Order date |
| Month | Month of the order |
| Quarter | Quarter of the year |
| Status | Order delivery status |
| Channel | Sales channel or marketplace |
| SKU | Product reference code |
| Category | Product category |
| Size | Product size |
| Qty | Number of units |
| Amount | Recorded sales amount |
| ship-city | Delivery city |
| ship-state | Delivery state |
| ship-postal-code | Delivery postal code |
| ship-country | Delivery country |
| B2B | Business-to-business indicator |

## 4. Data Cleaning and Preparation

Before performing the analysis, the raw dataset was reviewed and cleaned to improve data consistency and reliability.

The data-cleaning process included:

- Checking the dataset structure and column names.
- Identifying and handling missing values.
- Checking for duplicate records.
- Reviewing date and numerical data formats.
- Checking inconsistent text entries.
- Reviewing category and geographical values.
- Preparing the dataset for PivotTable analysis and dashboard creation.

**Why Data Cleaning Matters:**

Data cleaning helps improve the quality of the dataset, reduces inconsistencies and makes the analysis more reliable.

It also ensures that the information used in PivotTables and dashboard charts is organised and suitable for business analysis.

## 5. Data Analysis

PivotTables were used to summarise the sales data and identify important business trends.

The analysis covers:

- Monthly sales performance.
- Quarterly sales trends.
- Sales by gender.
- Sales by age group.
- Sales by product category.
- Sales by state.
- Sales by sales channel.
- Order status distribution.

These summaries make it easier to understand business performance without manually calculating figures from the raw dataset.

## 6. Dashboard Features

The Excel dashboard provides a visual overview of the sales analysis.

Key features include:

- **Sales Overview:** Displays important sales information.
- **Monthly Analysis:** Helps compare sales performance across different months.
- **Customer Analysis:** Shows sales distribution by gender and age group.
- **Product Analysis:** Highlights sales across different product categories.
- **Geographical Analysis:** Compares sales across different states.
- **Channel Analysis:** Shows the contribution of different marketplaces.
- **Order Status Analysis:** Displays delivered, returned, cancelled and refunded records.
- **Interactive Filtering:** Allows users to explore selected portions of the data using available Excel filters and slicers.

## 7. Key Performance Indicators (KPIs)

The following figures are calculated from the detailed dataset:

| KPI | Value | Description |
|---|---:|---|
| Total Recorded Amount | ₹2,11,76,377 | Sum of the Amount column |
| Total Quantity | 31,237 | Total units recorded |
| Unique Orders | 28,471 | Distinct order IDs |
| Unique Customers | 28,437 | Distinct customer IDs |
| Total Data Records | 31,047 | Total rows in the dataset |

**Note:** The recorded amount includes all order statuses. It should not automatically be interpreted as net revenue or profit.

## 8. Key Business Insights

The analysis of Vrinda Store's sales data reveals several interesting business patterns and customer trends.

### 8.1 Customer Gender Analysis

- Women contribute approximately **64% of the total recorded sales amount**.
- Men contribute approximately **36% of the total recorded sales amount**.
- This indicates that women represent the larger customer segment in terms of recorded sales value.
- The business may use this information to better understand customer preferences and product demand across gender groups.

### 8.2 Monthly Sales Performance

- **March recorded the highest monthly sales amount**, approximately ₹19.28 lakh.
- **November recorded the lowest monthly sales amount**, approximately ₹16.15 lakh.
- The difference between the highest and lowest months is approximately ₹3.13 lakh.
- Monthly analysis helps identify variations in sales performance throughout the year.
- These trends can help businesses understand seasonal demand and plan promotional activities.

### 8.3 Sales Channel Analysis

- **Amazon is the leading sales channel**, contributing approximately ₹75.20 lakh.
- Amazon represents the largest recorded sales contribution among the channels analysed.
- Sales channel analysis helps identify which marketplaces contribute more to overall business performance.
- Understanding channel performance can help businesses evaluate their marketplace presence and sales distribution.

### 8.4 Geographical Sales Analysis

- **Maharashtra is the highest-contributing state**, with approximately ₹29.90 lakh in recorded sales.
- State-wise analysis helps identify geographical areas with stronger customer demand.
- This information can help businesses understand regional sales distribution.
- Geographical insights can also support decisions related to marketing campaigns, inventory planning and regional business strategies.

### 8.5 Product Category Analysis

- **Set is the highest-contributing product category**, generating approximately ₹1.05 crore in recorded sales.
- Product category analysis helps identify which types of products contribute more to overall sales.
- It provides a better understanding of customer purchasing preferences.
- Businesses can use these insights to evaluate product demand and plan inventory accordingly.

### 8.6 Customer Age Group Analysis

- Adults represent the largest age group by recorded sales amount.
- Teenagers and seniors are also represented in the customer dataset.
- Age-group analysis helps understand how sales are distributed across different customer segments.
- This information can support more targeted marketing and customer engagement strategies.

### 8.7 Order Status Analysis

The dataset contains the following order status distribution:

| Order Status | Number of Records |
|---|---:|
| Delivered | 28,641 |
| Returned | 1,045 |
| Cancelled | 844 |
| Refunded | 517 |
| **Total** | **31,047** |

Key observations:

- Delivered records account for approximately **92.3%** of all dataset rows.
- Returned records account for approximately **3.4%**.
- Cancelled records account for approximately **2.7%**.
- Refunded records account for approximately **1.7%**.
- The majority of records are marked as delivered.
- Monitoring returned, cancelled and refunded records can help businesses understand order-related issues and identify areas that may need attention.

*Note: These percentages and counts represent dataset rows, not necessarily unique orders.*

### 8.8 Overall Business Understanding

Combining the different analyses provides a broader understanding of Vrinda Store's performance:

- Women are the larger customer segment by recorded sales amount.
- March is the strongest month in terms of recorded sales.
- Amazon is the leading sales channel.
- Maharashtra contributes the highest state-wise sales amount.
- Set is the leading product category.
- Adults represent the largest age group by recorded sales amount.
- Delivered records account for the majority of the dataset.

Together, these findings demonstrate how sales data can help businesses understand customer behaviour, product demand, marketplace performance and geographical sales patterns.

## 9. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and dashboard development |
| PivotTables | Data summarisation |
| PivotCharts | Visual representation of data |
| Excel Charts | Presenting sales trends |
| Slicers and Filters | Interactive data filtering |
| Excel Dashboard | Business reporting and visualisation |

## 10. Dashboard Snapshot

The following image provides a visual preview of the Vrinda Store Sales Dashboard.


<img width="1685" height="887" alt="image" src="https://github.com/user-attachments/assets/79b98d55-dedc-4438-9e38-b2b16b010a2b" />


## 11. Project Workflow

The project follows a structured data analysis workflow:

```text
Raw Sales Data
      ↓
Data Cleaning and Preparation
      ↓
Data Analysis
      ↓
PivotTables
      ↓
PivotCharts and Visualisation
      ↓
Interactive Excel Dashboard
      ↓
Business Insights
```

## 12. Skills Demonstrated

- Microsoft Excel
- Data Cleaning and Preparation
- Data Analysis
- PivotTable and PivotChart Creation
- Dashboard Development
- KPI Analysis
- Customer Segmentation
- Sales Trend Analysis
- Geographical Sales Analysis
- Data Visualisation
- Business Insights and Data Storytelling

## 13. Project Structure

```text
Vrinda-Sales-Report/
│
├── Vrinda_Sales_Report.xlsx
│
├── dashboard.png
│
└── README.md
```

## 14. How to Use

1. Download or clone this repository.
2. Open `Vrinda_Sales_Report.xlsx` using Microsoft Excel.
3. Navigate to the **Dashboard** sheet.
4. Explore the charts and sales summaries.
5. Use available filters and slicers to analyse different aspects of the sales data.
6. Visit the **Pivot Tables** sheet to explore the supporting calculations.
7. Visit the **Vrinda Store** sheet to inspect the detailed sales records.

## 15. Conclusion

The Vrinda Store Sales Analysis Dashboard demonstrates how raw business data can be transformed into meaningful information using Microsoft Excel.

By combining data cleaning, PivotTables, PivotCharts and dashboard visualisation, this project makes it easier to understand sales performance, customer behaviour, product trends, sales channels and geographical patterns.

The analysis highlights important business insights that can help organisations understand their customers, evaluate sales performance and make more informed business decisions.

**This project demonstrates the value of turning raw data into clear, meaningful and actionable business insights using Microsoft Excel.**

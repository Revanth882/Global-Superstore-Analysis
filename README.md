# Global Superstore – E-Commerce Data Analytics Project

## Project Overview
This project analyzes the Global Superstore e-commerce transaction dataset as part of the **Data Analysis Internship Programme at Primeor Solutions**.

The work follows the internship task structure:
- **Level 1 – Data Understanding & Cleaning (Excel)**
- **Level 2 – Data Analysis (MySQL)**
- **Level 3 – Power BI Dashboard**

The objective is to prepare the supplied dataset, perform business-focused analysis, and present the results through an interactive dashboard and a final business insights report.

## Business Problem
A business operating across different regions, markets, product categories, and customer segments needs to understand its sales and profitability performance. Total sales alone may not show which products or categories are profitable, which areas have weaker performance, or how discounts and shipping modes relate to business results.

This project uses transaction-level data to examine sales, profit, discounts, products, customers, geography, monthly trends, and shipping modes. The analysis helps identify areas that may require further business investigation.

## Project Requirements

The following tasks are based on the Primeor Solutions internship project brief.

### Level 1 – Data Understanding & Cleaning (Excel)

**Task 1: Data Cleaning**
- Remove duplicate records.
- Handle missing/null values.
- Standardize inconsistent text values.
- Fix incorrect date formats.
- Identify and correct invalid numerical values.
- Remove unnecessary spaces and formatting inconsistencies.

**Task 2: Basic Excel Analysis**
- Calculate total sales.
- Calculate total profit.
- Find average discount.
- Find the top 5 products by sales.
- Find the top 5 loss-making products.
- Analyze region-wise sales.

**Task 3: Pivot Tables & Charts**
- Sales by Region chart.
- Profit by Category chart.
- Segment-wise sales analysis.
- Monthly sales trend.

### Level 2 – Data Analysis (MySQL)

**Task 1: Import Data into SQL**
- Import the cleaned dataset into SQL.

**Task 2: SQL Queries**
The project brief specifies these 10 analysis topics:
1. Top 10 profitable products.
2. Top 10 customers by sales.
3. Region-wise total sales.
4. Category-wise average profit.
5. Highest discount category.
6. Orders with negative profit.
7. Monthly sales trend.
8. Market-wise revenue analysis.
9. Top-performing sub-categories.
10. Ship mode usage analysis.

**Task 3: Short Insights**
Prepare short insights based on the SQL analysis, such as:
- Which market generates the highest revenue?
- Which categories are least profitable?
- Which shipping mode is most commonly used?

### Level 3 – Power BI Dashboard

**Task 1: Create an Interactive Dashboard**

The internship brief specifies three dashboard pages:

**Page 1 – Executive Overview**
- Total Sales
- Total Profit
- Total Orders
- Average Discount

**Page 2 – Sales Analysis**
- Sales by Region
- Sales by Market
- Monthly Sales Trend
- Category Performance

**Page 3 – Product & Customer Insights**
- Top Products
- Top Customers
- Profit by Sub-Category
- Segment Analysis

**Task 2: Dashboard Features**
- Slicers/filters.
- Interactive visuals.
- KPI cards.
- Proper formatting.
- Consistent color theme.

## Dataset
| Attribute | Details |
|---|---|
| Dataset | Global Superstore cleaned transaction dataset |
| Records | 51,271 rows |
| Columns | 21 |
| Period | 2011–2014 |
| Tools | Microsoft Excel, MySQL, Power BI |

Main fields include order and shipping dates, customer details, segment, geography, market, region, product details, sales, quantity, discount, profit, and shipping cost.

## Tools & Technologies
- **Microsoft Excel** – data cleaning, validation, formulas, Pivot Tables and charts.
- **MySQL** – data import, date conversion, NULL handling and business analysis queries.
- **Power BI** – KPI cards, interactive visuals, report pages and slicers.

## Project Workflow

### 1. Excel
The supplied cleaned dataset was reviewed and analyzed. The Excel work includes key business calculations, product and loss-making product analysis, regional sales analysis, and Pivot Table/chart analysis for category profit, customer segments, and monthly sales.

### 2. MySQL
The SQL script creates the database and `orders` table, imports the cleaned data, converts date values using `STR_TO_DATE()`, and uses `NULLIF()` to preserve blank profit values as `NULL`.

The SQL script contains 10 business analysis queries corresponding to the topics listed in Level 2.

### 3. Power BI
The Power BI report contains three pages:
- Executive Overview
- Sales Analysis
- Product & Customer Insights

## Dashboard Screenshots

### 1. Executive Overview
![Executive Overview](Screenshots/Executive-Overview.png)

### 2. Sales Analysis
![Sales Analysis](Screenshots/Sales-Analysis.png)

### 3. Product & Customer Insights
![Product & Customer Insights](Screenshots/Product-Customer-Insights.png)
The report uses KPI cards, charts, slicers and interactive visuals to explore the business data.

## Key Findings
The following figures are based on the submitted cleaned dataset and project analysis:

- **Total Sales:** 12,635,222
- **Total Profit:** 1,467,497.61
- **Overall Profit Margin:** 11.61%
- **Distinct Orders:** 25,029
- **Distinct Customers:** 796
- **Average Discount:** 14.29%
- **Largest Market by Sales:** APAC, with sales of 3,581,785 (approximately 28.35% of total sales).
- **Category Margin:** Technology had a 13.98% margin; Furniture had a 6.97% margin.
- **Sub-category:** Tables recorded negative total profit of -64,113.45 and a negative margin of -8.48%.
- **Annual Sales Trend:** Sales increased from 2,259,569 in 2011 to 4,293,920 in 2014.

The observed relationship between higher discount bands and a greater share of loss-making rows is descriptive. It does not, by itself, prove that discounts caused the losses.

## Business Recommendations
Based on the analysis, areas for further investigation include:
1. Review high-discount transactions alongside product, market, customer and cost information.
2. Investigate lower-margin markets and regions to understand the factors affecting profitability.
3. Review the Tables sub-category to understand its negative total profit.
4. Examine Furniture pricing, discounting and product mix because it has the lowest category margin in the reported comparison.
5. Review shipping costs and delivery patterns while considering order size and destination.

These are investigation areas, not proven root causes.

## Repository Structure
The filenames below are suggested. Keep the names consistent with the files uploaded to your repository.

```text
Global-Superstore-Analysis/
│
├── Cleaned-Dataset.xlsx
├── Excel Analysis File.xlsx
├── SQL Queries File.sql
├── Power BI Dashboard.pbix
├── Final Business Insights Report.pdf
├── Business problem & Project requiremnets.docx
└── README.md
```

## How to Run the Project

### Excel
1. Download the cleaned dataset and Excel analysis workbook.
2. Open the workbook in Microsoft Excel.
3. Review the calculations, Pivot Tables and charts.

### MySQL
1. Open `SQL Queries File.sql` in MySQL Workbench.
2. Review the database and table creation statements.
3. Update the `LOAD DATA INFILE` path to the location of your local CSV file, if needed.
4. Run the script in order and review the query outputs.

### Power BI
1. Open `Power BI Dashboard.pbix` in Power BI Desktop.
2. If prompted, update the data source path to the location of the cleaned dataset.
3. Explore the three report pages and use the available slicers.

## Limitations
- The reviewed project files included the cleaned dataset, not the original raw workbook. Therefore, exact before-and-after cleaning changes cannot be independently compared.
- Fourteen blank values were identified in the `profit` column of the submitted cleaned workbook. They are treated as blank/NULL, not as zero.
- Monetary values are presented in the dataset's recorded units; no currency conversion has been applied.
- The discount-band comparison is descriptive and does not establish causation.
- Shipping measures may be affected by order size, destination and other factors.

## Deliverables
The internship brief lists the following final submission files:
- Cleaned Dataset (`.xlsx` or `.csv`)
- SQL Queries File (`.sql` or `.pdf`)
- Excel Analysis File
- Power BI Dashboard (`.pbix`)
- Final Business Insights Report (`.pdf`)

The brief also states that the required files should be submitted together in a single ZIP folder through the official submission link. The README and separate business problem document are additional project documentation for the GitHub portfolio.

## Conclusion
This project demonstrates a structured data analysis workflow using Excel, MySQL and Power BI. It covers data preparation, spreadsheet analysis, SQL querying, business insights and interactive dashboard reporting.

## Acknowledgement
This project was completed as part of the **Data Analysis Internship Programme at Primeor Solutions**, following the tasks described in the internship project brief.

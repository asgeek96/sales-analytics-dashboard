### 📊 Enterprise Sales Analytics Dashboard

<p align="center">
  <a href="https://github.com/asgeek96/sales-analytics-dashboard">
    <img width="900" alt="Enterprise Sales Analytics Dashboard" src="https://github.com/user-attachments/assets/3d4e281c-f1f3-4009-9f38-6a6e45adc9d9">
  </a>
</p>

An end-to-end sales analytics project built with **SQL Server, SSIS and Power BI**. The project uses a dedicated SQL Server database and a separate SSIS ETL package to prepare source data for reporting.

The 2-page Power BI dashboard analyses **$12.6M in sales, $1.47M in profit and 25K orders** across regions and product categories.

**DAX measures:** Total Sales, Total Profit, Profit Margin, Sales Last Year and Sales YoY % with a Date Table for time intelligence.

**Key findings:** The dataset shows 51.5% year-over-year sales growth. The Central region leads in sales, while some high-revenue products have below-average profit margins.

🔗 [View Project](https://github.com/asgeek96/sales-analytics-dashboard) · 📖 [Read Case Study](https://github.com/asgeek96/sales-analytics-dashboard/blob/main/retail-data-warehouse/docs/case-study.md)

---

## End-to-End Data Pipeline

```text
Source data (Excel / CSV)
        |
        v
SSIS ETL package
(Extract, transform and load)
        |
        v
Dedicated SQL Server database
        |
        v
Power BI data model and reports
```

The project has its own SQL Server database and SSIS package. The pipeline prepares source data for analysis, while Power BI provides the data model, DAX calculations, interactive reports and business insights.

## Business Problem

Retail businesses need to understand sales trends, identify profitable products and compare regional performance. This dashboard brings these measures together in an interactive report.

## Tech Stack

- SQL Server — dedicated project database
- SSIS — separate ETL package
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Excel / CSV source data

## Dashboard Features

### Executive Overview

- Total Sales: $12.6M
- Total Profit: $1.47M
- Profit Margin: 11.6%
- YoY Growth: 51.5%
- Total Orders: 25K
- Yearly sales and profit trends

### Detailed Analysis

- Sales by region
- Top 10 products
- Sales vs. Profit scatter analysis
- Interactive Year, Region and Category slicers

## Key Insights

- The Central region contributes the highest sales in the dataset.
- Certain products generate high revenue but comparatively low profit.
- The dataset records 51.5% year-over-year sales growth.

## DAX Measures

```DAX
Total Sales = SUM(Fact_Orders[Sales])
Total Profit = SUM(Fact_Orders[Profit])
Total Orders = DISTINCTCOUNT(Fact_Orders[OrderID])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))
Sales YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
```

## Dashboard Preview

### Executive Dashboard

<img width="1001" height="568" alt="Executive Sales Dashboard" src="https://github.com/user-attachments/assets/3d4e281c-f1f3-4009-9f38-6a6e45adc9d9" />

### Detailed Analysis

<img width="998" height="567" alt="Detailed Sales Analysis" src="https://github.com/user-attachments/assets/e73a1d39-3b27-4510-a169-7f2fb50ee237" />

## Project Structure

```text
Sales-Analytics-PowerBI/
├── dashboard/     # Power BI files and screenshots
├── data/          # Source dataset
├── docs/          # Case study, relationships and measures
└── README.md
```

## How to Use

1. Clone this repository.
2. Open the Power BI `.pbix` file in Power BI Desktop.
3. Explore the report using the interactive slicers.

## Skills Demonstrated

- SQL Server database use in an analytics pipeline
- SSIS ETL package development
- Power BI data modelling and report development
- DAX measures and time intelligence
- Interactive visualisation and business storytelling

## Dataset Note

The figures and findings describe the dataset used in this portfolio project; they should not be interpreted as results from a named real-world retailer.

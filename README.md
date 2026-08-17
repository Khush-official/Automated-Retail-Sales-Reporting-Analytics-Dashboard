# Automated Retail Sales Reporting & Analytics Dashboard

## About the Project

This is an Excel-based retail sales analysis project that I built to practice and demonstrate practical data analytics and reporting skills.

The project uses Power Query to combine multiple source files, clean and standardize the data, perform data-quality checks, and prepare the data for analysis.

The prepared data is then used with PivotTables, Excel charts, KPIs, and an interactive dashboard to understand sales and operational performance.

The main goal was to create a reusable reporting workflow that can be refreshed when new source files are added.

## Tools Used

* Microsoft Excel
* Power Query
* PivotTables
* Excel Charts
* Slicers
* Excel formulas

## Data Preparation

Power Query is used to:

* Combine multiple source files
* Clean inconsistent data
* Standardize column names and values
* Handle missing and invalid values
* Apply data-quality checks
* Use mapping tables to standardize values
* Create calculated fields for analysis
* Remove records that do not meet the defined validation rules

## Dashboard

The dashboard provides an interactive view of retail sales performance.

The main KPIs and analysis include:

* Total Orders
* Total Customers
* Gross Sales
* Net Sales
* Average Order Value (AOV)
* Return Analysis
* Order Status
* Data Quality
* Store Performance
* Category Performance
* Manufacturer Performance
* Product Demand
* Monthly Sales Performance
* Monthly Growth

Slicers allow users to filter the dashboard and explore the data from different perspectives.

## Data Quality

A data-quality validation process was included to identify records that could not be reliably used for analysis.

Records are categorized as:

* Good Rows
* Bad Rows
* Can't Validate

The main business analysis is based on the validated data.

## Power Query Automation

The project uses a folder-based Power Query workflow to process multiple source files.

The workflow is designed so that when new files following the expected structure are added to the source folder, the workbook can be refreshed to update the cleaned data, analysis, KPIs, and dashboard.

## Project Structure

Retail-Sales-Performance-Analytics-System

Retail_Sales_Performance_Analytics.xlsx

Source_Data

The Source_Data folder contains the source files used by Power Query.

## Workflow

Source Files → Power Query → Data Cleaning → Data Validation → PivotTables → Excel Charts → Dashboard

## What I Learned

Through this project, I practiced working with a complete data-analysis and reporting workflow.

The main areas I worked on were:

* Data cleaning
* Data transformation
* Data validation
* Power Query automation
* KPI analysis
* PivotTable analysis
* Dashboard development
* Business-focused sales analysis

## Project Goal

I created this project as part of my data analytics portfolio to demonstrate how Excel and Power Query can be used to transform raw sales data into a reusable reporting and dashboard solution.

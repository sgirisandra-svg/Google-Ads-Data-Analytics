
## Google Ads Performance & Sales Analytics

End-to-End Data Analytics Project | Microsoft Excel · Power BI · DAX

1. Project Overview

This project analyses Google Ads advertising and sales data using Microsoft Excel and Power BI.

It follows an end-to-end data analytics workflow, starting with data inspection and preparation in Excel, followed by calculations and PivotTable analysis. The prepared data is then imported into Power BI for transformation, data modelling, DAX calculations and interactive dashboard creation.

The dashboard focuses on sales, advertising cost, clicks, conversions, click-through rate, device performance, keywords, campaigns and location.

2. Project Objectives

- Inspect and understand the advertising dataset.
- Identify missing values and duplicate records.
- Perform data cleaning and preparation using Excel.
- Calculate important business metrics using Excel formulas.
- Summarise sales performance using PivotTables.
- Import and transform data using Power BI.
- Create DAX measures for key performance indicators.
- Analyse sales and advertising performance by device, keyword, campaign and location.
- Build an interactive dashboard to present business insights.

3. Tools and Technologies Used

Tool| Purpose
Microsoft Excel| Data inspection and preparation
Excel Formulas| Calculations and KPI analysis
Excel PivotTable| Sales summarisation
Power Query| Data transformation
Power BI Desktop| Data modelling and dashboard creation
DAX| Measures and calculations
GitHub| Project documentation and submission

4. Dataset Description

The dataset contains Google Ads performance and sales information.

Dataset details:

- Total records: 2,600
- Total columns: 13
- Unique Ad IDs: 2,600
- Date range: 1 November 2024 – 30 November 2024
- Location: Hyderabad
- Devices: Desktop, Mobile and Tablet
- Campaign-name values: 2
- Keyword values: 6

Column Description

Column Name| Description
Ad ID| Advertisement identifier
Campaign Name| Name of the advertising campaign
Clicks| Number of clicks received
Impressions| Number of times an advertisement was displayed
Cost| Advertising expenditure
Leads| Number of leads generated
Conversions| Number of successful conversions
Conversion Rate| Conversion rate provided in the dataset
Sale Amount| Revenue generated
Ad Date| Date of advertisement
Location| Location associated with the advertisement
Device| Device used
Keyword| Search keyword associated with the advertisement

5. Excel – Data Inspection and Cleaning

The first stage of the project was inspecting the dataset in Microsoft Excel.

Steps Performed

1. Opened the original Excel dataset.
2. Examined all column headings and records.
3. Checked the data types of different columns.
4. Inspected missing or blank values.
5. Checked duplicate records.
6. Reviewed campaign and keyword categories for spelling consistency.
7. Prepared the dataset for further analysis.

Data Quality Results

Data Quality Check| Result
Total Records| 2,600
Blank Cells| 0
Exact Duplicate Rows| 0
Unique Ad IDs| 2,600

Data quality observation: Two campaign-name variations were found: "Data Analytics Course" and "Data Analytcis Course". These should be reviewed before grouping campaign results.

6. Excel – Formulas and Calculations

Excel formulas were used to calculate important performance metrics.

The following formulas use the source worksheet's column arrangement and rows 2–2601.

Metric| Formula
Total Sales| "=SUM(I2:I2601)" 
Total Cost| "=SUM(E2:E2601)"
Total Clicks| "=SUM(C2:C2601)"
Total Impressions| "=SUM(D2:D2601)"
Total Leads| "=SUM(F2:F2601)"
Total Conversions| "=SUM(G2:G2601)"
Average Conversion Rate| "=AVERAGE(H2:H2601)"
Click Through Rate (CTR)| "=IFERROR(SUM(C2:C2601)/SUM(D2:D2601),0)"
Cost Per Click (CPC)| "=IFERROR(SUM(E2:E2601)/SUM(C2:C2601),0)"
Cost Per Conversion| "=IFERROR(SUM(E2:E2601)/SUM(G2:G2601),0)"

Results from the Full Dataset

Metric| Result
Total Sales| 3,897,924
Total Cost| 558,126.85
Total Clicks| 361,293
Total Impressions| 11,760,272
Total Leads| 52,010
Total Conversions| 16,985
CTR| Approximately 3.07%
CPC| Approximately 1.54
Cost Per Conversion| Approximately 32.87

7. Excel – PivotTable Analysis

A PivotTable was created to summarise sales performance by device.

Steps Performed

1. Selected the source dataset.
2. Navigated to Insert → PivotTable.
3. Added Device to the Rows section.
4. Added Sale Amount to the Values section.
5. Selected Sum as the calculation method.
6. Analysed total sales for each device.

Sales by Device

Device| Total Sales
Desktop| 1,332,138
Mobile| 1,314,277
Tablet| 1,251,509
Grand Total| 3,897,924

8. Power BI – Data Import and Transformation

After completing the Excel analysis, the dataset was imported into Power BI Desktop.

Data Import Steps

1. Opened Power BI Desktop.
2. Selected Home → Get Data.
3. Selected Excel Workbook.
4. Browsed and selected the project dataset.
5. Selected the required worksheet.
6. Clicked Transform Data to open Power Query Editor.

Data Transformation Steps

- Reviewed and corrected column headings where necessary.
- Checked and assigned appropriate data types.
- Inspected blank values and errors.
- Reviewed duplicate records.
- Checked category consistency.
- Applied the required transformations.
- Selected Close & Apply to load the prepared data.

9. Power BI – Data Modelling

Data modelling was reviewed after data transformation.

The modelling process included:

- Checking the loaded tables.
- Reviewing relationships between tables, where required.
- Avoiding unnecessary duplicate tables.
- Checking the aggregation of numerical columns.
- Ensuring slicers and visuals interact correctly.

10. DAX – Measures and Calculations

DAX measures were created to calculate important performance indicators.

Total Sales

Total Sales =
SUM('GoogleAds Data Analytics Sales'[Sale Amount])

Total Cost

Total Cost =
SUM('GoogleAds Data Analytics Sales'[Cost])

Total Clicks

Total Clicks =
SUM('GoogleAds Data Analytics Sales'[Clicks])

Total Impressions

Total Impressions =
SUM('GoogleAds Data Analytics Sales'[Impressions])

Total Conversions

Total Conversions =
SUM('GoogleAds Data Analytics Sales'[Conversions])

Total Leads

Total Leads =
SUM('GoogleAds Data Analytics Sales'[Leads])

Click Through Rate (CTR)

CTR =
DIVIDE([Total Clicks], [Total Impressions], 0)

Cost Per Click (CPC)

CPC =
DIVIDE([Total Cost], [Total Clicks], 0)

Cost Per Conversion

Cost Per Conversion =
DIVIDE([Total Cost], [Total Conversions], 0)

Conversion Rate (Clicks)

Conversion Rate (Clicks) =
DIVIDE([Total Conversions], [Total Clicks], 0)

Note: Replace the table name in these formulas if your Power BI Fields pane shows a different name.

11. Power BI – Dashboard Overview
Google Ads Performance Dashb0ard.png
An interactive dashboard titled Google Ads Performance Dashboard was created to analyse advertising and sales performance.

Key Performance Indicators (KPIs)

- Total Sales
- Total Cost
- Total Clicks
- Total Conversions
- CTR

Interactive Slicers

- Device
- Campaign Name
- Keyword

## Dashboard Visualisations
![Google Ads Performance Dashboard](images/Google%20Ads%20Performance%20Dashb0ard.png)
1. Total Cost and Total Sales by Device – compares advertising expenditure and sales across devices.
2. Total Sales by Keyword – analyses sales associated with different keywords.
3. Total Sales by Location – displays sales by location.
4. Total Sales by Campaign Name – compares campaign performance.
5. Sales Contribution by Device – shows the contribution of each device using a doughnut chart.

The slicers allow users to filter the dashboard and explore different aspects of advertising performance.

12. Dashboard KPI Snapshot

The supplied dashboard screenshot displays the following values:

KPI| Displayed Value
Total Sales| 665K
Total Cost| 93.64K
Total Clicks| 62K
Total Conversions| 3K
CTR| 3.11

Note: These dashboard values differ from the full Excel dataset totals. They may reflect filters, a different loaded dataset or different measure definitions. The Power BI figures should be checked against the full source before final submission

13. Key Findings

Based on the full Excel dataset:

- Desktop has the highest sales among the three devices.
- Mobile sales are close to Desktop sales.
- Tablet has the lowest sales among the three devices.
- The dataset contains records for Hyderabad only.
- Campaign-name spelling variations should be reviewed before interpreting campaign comparisons.

14. Conclusion

This project demonstrates an end-to-end data analytics process using Microsoft Excel and Power BI.

Excel was used for data inspection, cleaning, calculations and PivotTable analysis. Power BI was used for data transformation, modelling, DAX calculations and interactive dashboard development.

The project provides an overview of advertising expenditure, sales, clicks, conversions and device-wise performance. It also demonstrates how data analytics tools can transform raw data into meaningful business insights.

15. Skills Demonstrated

- Microsoft Excel
- Data Cleaning
- Data Quality Checking
- Excel Formulas
- PivotTable Analysis
- Power Query
- Data Transformation
- Data Modelling
- DAX Calculations
- KPI Development
- Data Visualisation
- Interactive Dashboard Creation
- Business Analysis
- GitHub Documentation

16. Project Structure

Google-Ads-Performance-Analysis/
│
├── README.md
│
├── Excel/
│   └── GoogleAds_Data_Analytics_Sales.xlsx
│
└── PowerBI/
    └── Google_Ads_Performance_Dashboard.pbix

---

Project Domain: Digital Marketing Analytics
Project Type: End-to-End Data Analytics
Tools Used: Microsoft Excel, Power BI, Power Query, DAX and GitHub



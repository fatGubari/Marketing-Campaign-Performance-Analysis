# Marketing Campaign Performance Analysis

## Project Overview
An end-to-end marketing campaign analysis project using Microsoft Excel and Power BI.

The purpose of this project is to analyze marketing campaign performance, evaluate marketing channels, identify campaign trends, measure marketing effectiveness, and provide actionable business recommendations.

## Tools & Technologies
- Microsoft Excel
- Power BI Desktop
- Power Query
- DAX
- Excel PivotTables

## Project Objectives
- Explore, clean, and prepare marketing campaign data.
- Identify missing values, duplicates, and data inconsistencies.
- Calculate important marketing KPIs.
- Analyze campaign performance across different campaign types.
- Evaluate marketing channel effectiveness.
- Analyze monthly marketing trends.
- Compare engagement, clicks, impressions, and marketing costs.
- Build an interactive Power BI dashboard.
- Provide data-driven business recommendations.

## Project Workflow
1. Data collection from Kaggle.
2. Data exploration and cleaning using Excel.
3. Data quality checks and validation.
4. Exploratory data analysis using Excel PivotTables.
5. Marketing KPI calculations.
6. Data import and transformation using Power Query.
7. DAX measures development.
8. Interactive Power BI dashboard development.
9. Business insights and recommendations.

## Key Performance Indicators
- Total Spend
- Total Clicks
- Total Impressions
- Overall Click-Through Rate (CTR)
- Average Conversion Rate
- Cost Per Click (CPC)
- Average ROI
- Average Engagement Score

## Key Findings
- **Marketing Investment:** The dashboard currently displays total marketing expenditure of $2.50bn, representing the aggregated Acquisition_Cost across the selected records.
- **Campaign Records:** The dashboard displays 40K campaign records under the current filter context, while the original dataset contains approximately 200,000 records. This discrepancy requires further validation.
- **Click Performance:** The dashboard reports approximately 110M total clicks across the analyzed records.
- **Click-Through Rate:** The displayed overall CTR is 9.98%, measuring the proportion of impressions that generated clicks.
- **Conversion Performance:** The dashboard reports an average conversion rate of 8.01% based on the available Conversion_Rate field.
- **Return on Investment:** The displayed average ROI is 5.00, providing an overview of the recorded ROI values.
- **Campaign Comparison:** Campaign types such as Influencer, Search, Display, Social Media, and Email are compared based on clicks and marketing expenditure.
- **Marketing Trends:** Time-series visualizations provide an overview of spending, clicks, and impressions across different months.
- **Channel Performance:** ROI is compared across marketing channels to help evaluate differences in recorded investment performance.

## Business Recommendations
- **Optimize Marketing Channels:** Regularly evaluate channel performance using ROI, CTR, CPC, and conversion rate. Prioritize channels demonstrating stronger performance while investigating opportunities to improve less effective channels.
- **Improve Campaign Effectiveness:** Compare campaign types based on clicks, impressions, and engagement scores. Use these insights to identify campaign strategies that attract more audience interaction.
- **Monitor Marketing Expenditure:** Track acquisition costs over time and compare spending across campaign types and channels to identify opportunities for better budget allocation.
- **Improve Audience Targeting:** Analyze Target_Audience, Customer_Segment, Location, and Language to identify differences in marketing engagement and develop more targeted campaigns.
- **Monitor Campaign Trends:** Use monthly performance analysis to identify changes in clicks, impressions, and spending, helping marketing teams respond to performance fluctuations.
- **Improve Data Collection:** Include actual conversion counts and revenue data in future marketing reports to enable more comprehensive financial analysis, including CPA and ROAS.

## Dashboard Preview
![Image Alt](Images/Marketing_Performance_Dashboard.png)

## Project Files
- Data/
- Excel/
- PowerBI/
- Images/
- README.md

## Data Limitations
- The dataset does not contain separate raw conversion counts or revenue values.
- Total conversions, total revenue, CPA, and ROAS cannot be reliably calculated from the available columns.
- Average Conversion Rate and Average ROI represent averages of the available records rather than necessarily weighted overall KPIs.
- The difference between the 200,000 source records and the 40K displayed campaign records requires further investigation of Power BI filters.

## Author
Data Analyst Portfolio Project BY Fatima Abdullah

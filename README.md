Fleet & Delivery Performance Analytics 🚚
📌 Project Overview
This project focuses on building an end-to-end Data Engineering Pipeline using Databricks to analyze logistics operations, delivery performance, driver efficiency, and fleet utilization.

The project uses the Medallion Architecture to ingest raw logistics data, perform data cleaning and validation, generate business-level analytics, and visualize insights through an interactive Databricks AI/BI Dashboard.

🎯 Business Objectives
Analyze overall delivery performance and on-time delivery rates.
Identify routes with frequent delivery delays.
Evaluate driver performance and experience.
Analyze vehicle breakdowns and fleet utilization.
Identify major reasons for delayed deliveries.
Improve data quality through validation and rejection handling.
🛠️ Technologies Used
Platform: Databricks
Programming: Python, PySpark
Storage: Delta Lake
Data Ingestion: Auto Loader
Data Engineering: Lakeflow Spark Declarative Pipelines (SDP)
Architecture: Medallion Architecture (Bronze, Silver, Gold)
Orchestration: Databricks Workflows
Visualization: Databricks AI/BI Dashboard
📂 Dataset Description
The project uses four CSV files containing synthetic logistics data from January to June 2026.

Dataset	Records	Description
drivers.csv	47	Driver information
vehicles.csv	38	Fleet and vehicle details
routes.csv	25	Delivery route information
deliveries.csv	4,440	Delivery transaction records
🏗️ Data Engineering Architecture
The pipeline follows the Medallion Architecture.

1. Bronze Layer – Raw Data Ingestion
Ingested four CSV files using Databricks Auto Loader.
Preserved original source records without applying transformations.
Maintained source columns as strings.
Added ingestion_timestamp and source_file_name.
Stored the ingested data as Delta streaming tables.
2. Silver Layer – Data Cleaning & Validation
Removed unwanted spaces and standardized text values.
Converted dates, timestamps, and numerical columns into appropriate data types.
Identified duplicate records and missing values.
Applied validation rules to maintain data quality.
Separated valid and rejected records.
Captured rejection reasons for invalid records.
3. Gold Layer – Business Analytics
Created four analytical tables to generate meaningful business insights.

gold_delivery_performance: Analyzed total deliveries, on-time deliveries, late deliveries, delay reasons, and average delay.
gold_route_performance: Evaluated route-wise delivery performance and delays.
gold_driver_performance: Analyzed driver efficiency, delivery performance, and on-time rates.
gold_vehicle_performance: Evaluated vehicle performance, breakdown delays, and load utilization.
⚙️ Pipeline Orchestration
Developed the data pipeline using Lakeflow Spark Declarative Pipelines.
Managed dependencies between Bronze, Silver, and Gold layers.
Used Databricks Workflows to orchestrate pipeline execution.
Included post-pipeline data validation.
📊 Dashboard Development
Developed a three-page interactive Fleet & Delivery Performance Dashboard using Databricks AI/BI.

Page 1: Delivery Overview
Total Deliveries: 4.29K
On-time Rate: 74.84%
Late Deliveries: 1.05K
Average Delay: 231.28 minutes
Daily On-time Rate Trend
Late Deliveries by Hub
Delay Reasons
On-time Rate by Route Type
Page 2: Routes and Drivers
Total Routes: 24
Lowest Route On-time Rate: 32.31%
Total Drivers: 40
Drivers Below 70% On-time: 9
On-time Rate by Route
Average Delay by Route
Driver Ranking by On-time Rate
On-time Rate by Driver Experience
Page 3: Vehicles and Fleet
Total Vehicles: 32
Breakdown Delays: 207
On-time Rate: 74.84%
Average Load Utilization: 42.05%
On-time Rate by Vehicle Type
Breakdown Delays by Vehicle
Load Utilization by Vehicle
Late Deliveries by Vehicle Type
💡 Key Insights
Overall on-time delivery performance was 74.84%.
Approximately 1.05K deliveries were identified as late.
Mumbai recorded the highest number of late deliveries among the hubs.
Traffic was the leading recorded reason for delivery delays.
Nine drivers had an on-time delivery rate below 70%.
Vehicle load utilization averaged 42.05%.
Van deliveries recorded the highest late delivery volume among vehicle types.
📌 Conclusion
This project provided practical experience in building an end-to-end data engineering solution using Databricks. By implementing the Medallion Architecture, data quality validation, automated pipeline processing, and interactive dashboards, the project transforms raw logistics data into meaningful operational insights.

It demonstrates how data engineering and analytics can support better delivery monitoring, driver performance evaluation, and fleet management.

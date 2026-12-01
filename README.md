Azure IoT Real-Time Streaming Data Pipeline

📌 Project Overview 

This project demonstrates an end-to-end real-time data engineering pipeline using Microsoft Azure and Azure Databricks. It simulates IoT device data being streamed into Azure Event Hubs, processed through Databricks using PySpark Structured Streaming, and transformed into business-ready data for visualization in Power BI.

The goal is to build a scalable streaming pipeline that ingests real-time data, processes it through a Medallion Architecture (Bronze, Silver, and Gold), and provides insights through interactive dashboards.

The pipeline is designed so that when new IoT events are generated and published to Azure Event Hubs, the data can be processed and reflected in the dashboard with minimal delay.
   
⸻

🏗️ Architecture

High-Level Data Flow:

IoT Data Generator → Azure Event Hubs → Azure Databricks → Delta Lake (Bronze → Silver → Gold) → Power BI Dashboard

Architecture Components

* IoT Data Source: Generates simulated real-time IoT sensor events.
* Azure Event Hubs: Acts as the streaming ingestion platform, receiving and buffering real-time events.
* Azure Databricks: Processes streaming data using PySpark Structured Streaming.
* Delta Lake: Stores processed data in Bronze, Silver, and Gold layers.
* Power BI: Connects to the processed Gold layer to build interactive dashboards and visualize insights.

⸻

🔄 Data Processing Workflow

1. Data Ingestion

Simulated IoT events are generated and continuously published to Azure Event Hubs.

Event Hubs is used as the real-time ingestion layer, allowing incoming events to be received and consumed by downstream processing systems.

2. Bronze Layer – Raw Data

The Bronze layer stores the raw data received from the streaming source.

* Preserves the original incoming data.
* Stores raw event payloads with minimal processing.
* Maintains a record of incoming events for downstream processing.
* Serves as the foundation for further transformations.

3. Silver Layer – Cleansed and Transformed Data

The Silver layer processes the raw data from Bronze.

Transformations may include:

* Parsing JSON data.
* Applying predefined schemas.
* Handling null and malformed records.
* Data type conversions.
* Data cleansing and validation.
* Removing duplicate records where applicable.
* Standardizing columns and data formats.

4. Gold Layer – Business-Ready Data

The Gold layer contains aggregated and business-ready data prepared for reporting and analytics.

Depending on the dashboard requirements, transformations may include:

* Aggregating sensor readings.
* Calculating KPIs and metrics.
* Analyzing device-level performance.
* Identifying temperature, humidity, or other sensor trends.
* Creating datasets optimized for analytical queries.

5. Data Visualization

The Gold layer will be connected to Power BI to develop interactive dashboards.

The dashboards will provide insights into IoT device activity, sensor readings, trends, and other business metrics.

The objective is to enable newly ingested streaming data to be processed and reflected in the dashboard with minimal latency, subject to the processing and refresh configuration.

⸻

🥉 Medallion Architecture

This project follows the Medallion Architecture to organize data into progressively refined layers.

Layer	Purpose	Data Type
Bronze	Stores incoming raw streaming data	Raw IoT events
Silver	Cleans, validates, and transforms data	Structured and cleansed data
Gold	Prepares aggregated datasets for analytics	Business-ready data

⸻

🛠️ Technology Stack

Technology	Purpose
Microsoft Azure	Cloud platform
Azure Event Hubs	Real-time event ingestion
Azure Databricks	Streaming data processing
Apache Spark	Distributed data processing
PySpark Structured Streaming	Real-time stream processing
Delta Lake	Reliable data storage
Azure Data Lake Storage (ADLS)	Cloud data storage
Power BI	Dashboarding and data visualization
Python	Data generation and processing
Git & GitHub	Version control and project management

⸻

📊 Expected Dashboard Insights

The Power BI dashboard will be designed based on the requirements and available IoT data.

Potential metrics and visualizations include:

* Total number of events received.
* IoT device activity and status.
* Sensor readings over time.
* Average, minimum, and maximum sensor values.
* Device-level metrics.
* Trends and anomalies in sensor readings.
* Real-time or near-real-time monitoring of incoming data.

⸻

🎯 Project Objectives

* Build an end-to-end real-time streaming data pipeline.
* Ingest IoT data using Azure Event Hubs.
* Process streaming data using PySpark Structured Streaming.
* Implement the Bronze, Silver, and Gold Medallion Architecture.
* Store processed data using Delta Lake.
* Perform data cleansing, transformations, and aggregations.
* Create business-ready datasets for analytics.
* Integrate processed data with Power BI.
* Build dashboards to monitor and analyze IoT data.
* Understand real-time data processing and cloud-based data engineering workflows.

⸻

📁 Project Structure

databricks-stream-processing/
│
├── README.md
│
├── data/
│   └── sample_data/
│
├── notebooks/
│   ├── 01_event_hub_ingestion/
│   ├── 02_bronze_layer/
│   ├── 03_silver_layer/
│   ├── 04_gold_layer/
│   └── 05_powerbi_integration/
│
├── scripts/
│   └── iot_data_generator.py
│
├── dashboards/
│   └── powerbi/
│
├── config/
│
└── docs/
    └── architecture/

The project structure may evolve as development progresses.

⸻

🚀 Project Status

Status: In Progress 🚧

The project is currently in the planning and development phase. Azure infrastructure setup, event ingestion, streaming processing, data transformations, and dashboard development will be implemented incrementally.

Phase	Description	Status
Phase 1	Project architecture and planning	✅ Completed
Phase 2	Azure resource setup	⏳ Planned
Phase 3	Azure Event Hubs configuration	⏳ Planned
Phase 4	IoT data generation and ingestion	⏳ Planned
Phase 5	Databricks streaming integration	⏳ Planned
Phase 6	Bronze layer implementation	⏳ Planned
Phase 7	Silver layer transformations	⏳ Planned
Phase 8	Gold layer aggregations	⏳ Planned
Phase 9	Power BI integration	⏳ Planned
Phase 10	Dashboard development and testing	⏳ Planned

⸻

🔮 Future Enhancements

* Implement event-time processing.
* Handle late-arriving events.
* Implement checkpointing for streaming reliability.
* Add monitoring and error handling.
* Optimize streaming workloads.
* Implement data quality checks.
* Add automated deployment and CI/CD.
* Extend the pipeline to support additional IoT devices and event types.

⸻

👨‍💻 Author

Thanush

Data Engineering Project | Azure | Databricks | PySpark | Streaming | Delta Lake | Power BI

⸻

This project is being developed for hands-on learning and portfolio demonstration of cloud-based real-time data engineering concepts.


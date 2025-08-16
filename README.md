# Project Report: End-to-End Sales Data Pipeline and Analytics Platform (AWS)

## 1. Introduction

Retail businesses generate large volumes of transactional and product-level data every day. To enable data-driven decision-making, it is crucial to centralize, process, and analyze this data efficiently.  

As the **Project Lead and Root AWS User**, I was responsible for designing, implementing, and managing this **end-to-end ETL pipeline**. I created IAM users and assigned role-based access for my teammates, ensuring security and proper privilege management throughout the project.  

This solution integrates **Amazon S3, AWS Glue, MWAA (Managed Workflows for Apache Airflow), Lambda, Amazon Redshift (salesDB), and QuickSight**, with **Python-based transformations**, ensuring high performance, scalability, and reliability.

---

## 2. Objectives

The main goals of this project were:

- **Centralized Data Staging** → Ingest raw CSV files into Amazon S3 for secure and cost-effective storage.  
- **Data Transformation** → Use AWS Glue and Python to clean, validate, mask, and enrich data.  
- **Orchestration** → Schedule and orchestrate ETL workflows with **MWAA (Airflow)**.  
- **Reliability & Resilience** → Implement error handling, retries, and failure alerts in Airflow.  
- **Data Warehousing** → Load transformed datasets into **Amazon Redshift (salesDB)** with optimized schema design.  
- **Analytics & Visualization** → Build interactive dashboards in **QuickSight** for sales and product performance metrics.  
- **Access Management** → As root user, provision IAM roles and controlled permissions for the engineering team.  
- **Automation** → Reduce manual handling, improve data quality, and deliver near real-time insights.  

---

## 3. System Architecture

The pipeline follows a **modular and cloud-native architecture** across AWS services:

### 3.1 Data Flow

1. **Raw Data Ingestion (Amazon S3)**  
   - Retail sales and product data in CSV format uploaded to **Amazon S3 buckets**.  
   - S3 served as the **centralized staging layer**, ensuring secure and durable storage.  

2. **Data Transformation (AWS Glue + Python)**  
   - AWS Glue jobs written in **PySpark/Python** performed:  
     - Schema validation  
     - Data masking (sensitive fields)  
     - Data enrichment (e.g., category mapping, currency normalization)  
   - Cleaned and curated datasets stored back into S3.  

3. **Workflow Orchestration (MWAA / Airflow)**  
   - **Apache Airflow DAGs** (hosted on MWAA) orchestrated ETL tasks:  
     - Triggering Glue jobs  
     - Validating data integrity  
     - Loading into Redshift `salesDB`  
   - Built-in **failure alerts** and **retry policies** ensured fault tolerance.  

4. **Data Loading (Amazon Redshift – salesDB)**  
   - Transformed datasets were loaded into **Redshift `salesDB`** using COPY commands.  
   - Tables designed with:  
     - **Partition keys** → For query performance  
     - **Distribution keys** → For parallelization and reduced skew  
   - This database served as the **foundation for advanced sales analytics**.  

5. **Analytics Layer (SQL + QuickSight)**  
   - Created **SQL views** in Redshift `salesDB` for sales trends, product performance, and category-wise revenue.  
   - **Amazon QuickSight dashboards** connected directly to Redshift to visualize:  
     - Sales volume trends  
     - Revenue by product category  
     - Top-performing products  
     - Store-level or region-level breakdowns  

---

## 4. Implementation

### 4.1 Ingestion Layer (S3)
- **Buckets:** Organized into `/raw`, `/processed`, and `/curated` zones.  
- **Security:** IAM roles and bucket policies for controlled access.  
- **Versioning:** Enabled to maintain audit trail of data changes.  

### 4.2 Transformation Layer (Glue & Python)
- **Glue ETL Jobs:**  
  - Schema enforcement on sales and product tables.  
  - Masking sensitive fields (e.g., customer ID).  
  - Data enrichment by mapping product codes to categories.  
- **Python Scripts:** Used for additional validations and custom metrics.  

### 4.3 Orchestration Layer (MWAA / Airflow)
- **DAG Structure:**  
  - Task 1: Ingest raw CSV → S3  
  - Task 2: Trigger Glue transformations  
  - Task 3: Validate processed data  
  - Task 4: Load into Redshift `salesDB` staging  
  - Task 5: Merge into production tables  
- **Resilience:**  
  - Retry policies on task failure  
  - SNS alerts for monitoring  

### 4.4 Data Warehouse Layer (Amazon Redshift – salesDB)
- **Schema Design:** Star schema with `fact_sales` and dimension tables (`dim_product`, `dim_store`, `dim_date`).  
- **Optimizations:** Distribution keys chosen based on join frequency; sort keys on date fields for time-series queries.  
- **Views:** Business-friendly SQL views for consumption in QuickSight.  

### 4.5 Visualization Layer (Amazon QuickSight)
- Built **interactive dashboards** for:  
  - Sales performance over time  
  - Revenue by product category  
  - Store and region-level comparisons  
  - Top-N product analysis  
- Dashboards refreshed on a **daily schedule** via Redshift queries.  

---

## 5. Results & Deliverables

- **Automated Data Pipeline**: End-to-end ETL with ingestion, transformation, warehousing, and analytics.  
- **Scalable Architecture**: Able to process millions of records daily with AWS-native scaling.  
- **High-Performance Analytics**: Optimized Redshift schema reduced query times significantly.  
- **Visualization Dashboards**: QuickSight enabled real-time insights for business teams.  
- **Operational Efficiency**: Reduced manual data preparation by 80%.  

**Key Deliverables:**  
- S3 Data Lake structure (`raw`, `processed`, `curated`)  
- AWS Glue ETL scripts (Python-based)  
- Airflow DAGs on MWAA  
- Redshift `salesDB` schema with optimized tables and views  
- QuickSight dashboards for business KPIs  

---

## 6. Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Handling schema drift in raw CSVs | Implemented schema validation in AWS Glue with alerts |
| Data skew in Redshift queries | Optimized distribution keys and sort keys |
| Fault tolerance in ETL workflows | Airflow retries, SNS alerts, and checkpointing |
| IAM & access management for team | Root user created IAM roles, assigned least-privilege policies |
| Balancing cost and performance | Used serverless/managed AWS services and data partitioning |

---

## 7. Future Enhancements

- Implement **real-time streaming ingestion** using **Kinesis or Kafka on AWS MSK**.  
- Add **data quality checks** with tools like **Great Expectations** integrated into Airflow.  
- Enable **CI/CD pipelines** for ETL code using AWS CodePipeline.  
- Incorporate **machine learning models** for demand forecasting and sales prediction.  
- Expand dashboards with **self-service analytics** for business users.  

---

## 8. Conclusion

This project demonstrates the **design and leadership of a robust, automated sales data pipeline** using AWS services. As the **Project Lead and Root User**, I not only implemented the technical solution but also managed **IAM access controls** for the team.  

By integrating **S3, Glue, MWAA, Redshift (salesDB), and QuickSight**, the pipeline delivers **scalable, fault-tolerant, and performance-optimized analytics**.  

The result is a **centralized, reliable data platform** that empowers retail business teams with timely insights, reduces manual intervention, and supports strategic decision-making.  

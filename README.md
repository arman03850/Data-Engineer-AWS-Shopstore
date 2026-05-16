# 🛒 Superstore Sales Analysis
### End-to-End Serverless Data Pipeline on AWS

![AWS](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Glue](https://img.shields.io/badge/AWS_Glue-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Athena](https://img.shields.io/badge/Amazon_Athena-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![QuickSight](https://img.shields.io/badge/Amazon_QuickSight-8C4FFF?style=for-the-badge&logo=amazonaws&logoColor=white)

---

## 📌 Overview

A **fully serverless, end-to-end Data Engineering pipeline** on AWS that ingests, catalogs, queries, and visualises Superstore sales data. The pipeline simulates a real-world incremental (daily) data loading pattern — no servers, no infrastructure to manage.

> **Goal:** Ingest raw Superstore CSV data into S3 with Hive-style partitioning, auto-catalog it with AWS Glue, run SQL analytics via Athena, and surface business insights in QuickSight — all serverlessly.

---

## 🏗️ Architecture

### End-to-End Pipeline

```mermaid
flowchart LR
    A[("📦 Kaggle\nSuperstore Dataset")]:::source --> B["💻 Local Machine\n(CSV Upload)"]:::local
    B -->|"Hive-style partition\nsnapshot_day=YYYYMMDD"| C[("🪣 Amazon S3\nRaw + Partitioned")]:::s3
    C --> D["🔍 AWS Glue Crawler\nAuto Schema Detection"]:::glue
    D --> E[("📖 Glue Data Catalog\nMetadata + Partitions")]:::catalog
    E --> F["🔎 Amazon Athena\nServerless SQL"]:::athena
    F --> G["📊 Amazon QuickSight\nInteractive Dashboards"]:::qs
    G --> H["💡 Business Insights\nKPIs · Charts · Filters"]:::output

    classDef source   fill:#E8E8E8,color:#232F3E,stroke:#aaa
    classDef local    fill:#232F3E,color:#fff,stroke:none
    classDef s3       fill:#569A31,color:#fff,stroke:none
    classDef glue     fill:#FF9900,color:#fff,stroke:none
    classDef catalog  fill:#FF9900,color:#fff,stroke:none
    classDef athena   fill:#232F3E,color:#FF9900,stroke:none
    classDef qs       fill:#8C4FFF,color:#fff,stroke:none
    classDef output   fill:#107C10,color:#fff,stroke:none
```

### Data Flow — Layer by Layer

```mermaid
flowchart TD
    subgraph INGEST["📥 INGESTION"]
        I1["Raw CSV (Kaggle)"] --> I2["Partition by date\nsnapshot_day=YYYYMMDD"] --> I3["Upload to S3"]
    end

    subgraph CATALOG["🗂️ CATALOGING — AWS Glue"]
        C1["Glue Crawler\nscans S3 prefix"] --> C2["Auto-detects schema\n& partitions"] --> C3["Writes to\nGlue Data Catalog"]
    end

    subgraph QUERY["🔎 QUERY — Amazon Athena"]
        Q1["SQL on S3\n(no data movement)"] --> Q2["Views &\naggregations"] --> Q3["Business metrics\n& KPIs"]
    end

    subgraph VIZ["📊 VISUALIZATION — QuickSight"]
        V1["Connect to Athena"] --> V2["Build datasets"] --> V3["Interactive\nDashboards"]
    end

    INGEST --> CATALOG --> QUERY --> VIZ
```

---

## 🛠️ Tech Stack

| Category | Service | Purpose |
|---|---|---|
| ☁️ Cloud | Amazon Web Services | Cloud infrastructure |
| 🪣 Storage | Amazon S3 | Raw + partitioned data lake storage |
| 🔍 Cataloging | AWS Glue + Glue Crawler | Auto schema discovery & metadata management |
| 🔎 Query Engine | Amazon Athena | Serverless SQL directly on S3 |
| 📊 Visualization | Amazon QuickSight | Business dashboards & KPIs |
| 🔐 Security | AWS IAM | Secure access management |
| 📂 Dataset | Superstore Sales (Kaggle) | Source data |

---

## 📁 Project Structure

```
superstore-aws-data-engineering/
│
├── README.md
│
├── data/
│   └── sample_orders.csv              ← Sample file (full dataset from Kaggle)
│
├── scripts/
│   └── sample_athena_queries.sql      ← All SQL queries used in Athena
│
└── .gitignore
```

### S3 Bucket Layout

```
s3://your-bucket-name/
└── orders/
    ├── snapshot_day=20170101/
    │   └── orders_20170101.csv
    ├── snapshot_day=20170102/
    │   └── orders_20170102.csv
    └── snapshot_day=20170103/
        └── orders_20170103.csv
```

> Hive-style partitioning (`snapshot_day=YYYYMMDD`) allows Athena to skip irrelevant partitions and dramatically reduce query cost and latency.

---

## 📋 Implementation Details

### 1 · IAM Setup — Security First

- Created a dedicated **IAM user** with scoped permissions instead of using the root account.
- Applied **least-privilege principle** for accessing S3, Glue, Athena, and QuickSight.

### 2 · Storage Layer — Amazon S3

- Created a uniquely named S3 bucket to store raw and partitioned data.
- Organised data using **Hive-style partitioning**: `snapshot_day=YYYYMMDD`.
- Uploaded daily incremental files — simulating real-world production ingestion patterns.

### 3 · Data Cataloging — AWS Glue

- Ran **Glue Crawler** on the S3 prefix to auto-discover schema and partitions.
- Crawler automatically inferred data types and registered partition metadata in the **Glue Data Catalog**.
- Result: a queryable table in the catalog without writing any schema manually.

### 4 · Query Layer — Amazon Athena

Ran serverless SQL queries directly on S3 with **zero data movement**. Key analyses performed:

| Analysis | Description |
|---|---|
| Sales by Region | Regional revenue breakdown |
| Category Performance | Sales & profit by product category |
| Segment Analysis | Consumer vs Corporate vs Home Office |
| YoY Growth | Year-over-year revenue comparison |
| Top Products | Highest revenue & margin SKUs |
| Customer Analysis | Top customers by lifetime value |
| Profit Analysis | Discount impact on profitability |

### 5 · Visualization — Amazon QuickSight

- Connected QuickSight directly to Athena as the data source.
- Built interactive dashboards with **filters, bar charts, line graphs, and KPI cards**.

---

## 📈 Key Learnings

- How **S3 Hive-style partitioning** impacts Athena query performance and cost
- How **Glue Crawler** handles partition detection and schema evolution automatically
- Importance of **IAM least-privilege policies** vs. blanket administrator access
- **Cost optimisation** in serverless services — partition pruning, columnar formats
- Difference between raw data and cataloged, queryable data in a data lake
- Building a **production-grade folder structure** for an S3 data lake
- Connecting AWS services end-to-end in a cohesive, serverless pipeline

---

## 🚀 Roadmap

- [x] IAM user setup with scoped permissions
- [x] S3 bucket with Hive-style partitioned structure
- [x] AWS Glue Crawler — auto schema & partition detection
- [x] Amazon Athena SQL analytics & views
- [x] Amazon QuickSight dashboards
- [ ] AWS Glue ETL Jobs — automated data cleaning & transformation
- [ ] AWS Lambda — event-driven daily ingestion trigger
- [ ] Amazon EventBridge — schedule crawlers and ETL jobs
- [ ] CloudWatch — pipeline monitoring & alerting
- [ ] AWS Lake Formation — data governance & access control

---

## ⚡ Getting Started

### Prerequisites

- Active AWS account
- IAM user with permissions for S3, Glue, Athena, and QuickSight
- Superstore dataset downloaded from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

### Setup Steps

```bash
# 1. IAM Setup
#    Create an IAM user and attach required service policies
#    (S3FullAccess, GlueFullAccess, AthenaFullAccess, QuickSightAccess)

# 2. Create S3 Bucket
#    Enable versioning (optional but recommended)
#    Create folder structure: orders/snapshot_day=YYYYMMDD/

# 3. Upload Data with Partitioning
#    Upload CSV files into the appropriate snapshot_day= partition folders

# 4. Run Glue Crawler
#    Create a crawler pointing to s3://your-bucket/orders/
#    Run crawler → verify table appears in Glue Data Catalog

# 5. Query in Athena
#    Set an S3 output location for query results
#    Run queries from scripts/sample_athena_queries.sql

# 6. Connect QuickSight
#    Add Athena as a data source
#    Build datasets from the Glue-cataloged tables
#    Create dashboards with charts and KPI cards
```

---

## 📂 Dataset

**Superstore Sales Dataset**  
Source: [Kaggle — vivek468/superstore-dataset-final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

Contains order-level retail sales data including order dates, customer segments, product categories, regions, sales, profit, and discount columns — ideal for end-to-end data pipeline practice.

---

## 👨‍💻 Author

**Arman Farooqui**  
*Aspiring Data Engineer*

[![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Athena](https://img.shields.io/badge/Athena-232F3E?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/athena)
[![QuickSight](https://img.shields.io/badge/QuickSight-8C4FFF?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/quicksight)

---

> ⭐ **Star this repository** if you found it helpful!  
> Built with ❤️ for learning Data Engineering on AWS
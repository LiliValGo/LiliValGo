# Hi, I'm Lilia Valencia Gonzalez 👋

**Data Engineer** by day, **Environmental Engineer** at heart. 

I used to study how to clean up messy ecosystems; now I clean up messy data pipelines. Same problem-solving mindset, slightly fewer muddy boots.

Currently, I build batch and streaming lakehouse pipelines across **GCP, AWS, and Azure**, focusing on data quality, reproducible infrastructure, and turning chaotic real-world data into decision-ready datasets. Beyond moving data from point A to point B, I love applying my environmental engineering background to extract meaningful insights from environmental and climate data—because knowing *how* to build the pipeline is great, but understanding the physical reality behind the numbers is where the real value lives.

---

### What I actually work on

* **Pipelines & architecture** — Medallion / lakehouse patterns (`Bronze → Silver → Gold`), from sub-15-min streaming ingestion to batch ELT (and yes, making sure they don't wake anyone up at 3 AM).
* **Transformations** — SQL and dbt models that run the exact same way locally (**DuckDB**) and in the cloud (**BigQuery**), because "it works on my machine" isn't a deployment strategy.
* **Data quality** — Validation rules, expectations-as-code, and automated tests in CI so bad data gets caught before it hits a dashboard.
* **Infrastructure as code** — Terraform, containers, and serverless (**Cloud Run, AWS Lambda**) for setups that can be rebuilt without panic.
* **Governance & compliance** — **Unity Catalog** access control, pseudonymization, and auditable GDPR right-to-be-forgotten workflows.
* **Environmental & climate data** — Bridging domain knowledge with modern data stacks to analyze climate patterns, environmental metrics, and sustainability datasets with rigor.

---

### My data philosophy (the realistic version)
* Clean data is a myth, so I design for resilience and observability instead.
* Good documentation is a love letter to your future self.
* Domain context matters—especially when the data represents the real world and our climate.


---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![GCP](https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?logo=amazonaws&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-0175E2?logo=databricks&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

---

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [gcp-data-engineer-demand-pipeline](https://github.com/LiliValGo/gcp-data-engineer-demand-pipeline) | Batch pipeline that tracks data-engineering job demand in LATAM. Medallion architecture, dbt models, DuckDB locally and BigQuery + Cloud Run on GCP, plus an MCP server for LLM querying. | Python · dbt · DuckDB · BigQuery · Cloud Run · Terraform |
| [eurobank-lakehouse](https://github.com/LiliValGo/eurobank-lakehouse) | Multicloud lakehouse on Databricks: S3 · ADLS · GCS unified with Unity Catalog — sub-15-min ingestion with Auto Loader file events, auditable GDPR right-to-be-forgotten, and FinOps with system tables. | Databricks · Unity Catalog · Delta Lake · Auto Loader · Terraform |
| [ETL-Pipeline-Environmental-Crimes](https://github.com/LiliValGo/ETL-Pipeline-Environmental-Crimes) | ETL from a public API to PostgreSQL and S3, with structured logging, unit tests and serverless ingestion. | Python · pandas · AWS Lambda · S3 · PostgreSQL |
| [NLP-for-IPCC-Climate-Reports](https://github.com/LiliValGo/NLP-for-IPCC-Climate-Reports) | Web scraping, PDF processing and NLP to extract and analyze IPCC climate reports. | Python · spaCy · pandas |
| [AuriData](https://github.com/LiliValGo/AuriData) | Compact, containerized ETL system for historical loads with strict validation. | Python · Docker |
| [IRCA-Analysis-System](https://github.com/LiliValGo/IRCA-Analysis-System) | CLI that computes water-quality risk (IRCA) from geolocated records. | Rust · DuckDB |

---

## Community

- Organizer at **Google Developers Group (GDG)**
- Regular participant in data-centric hackathons, using my environmental engineering
  background to extract insights from environmental and climate data

---

## Find me

[LinkedIn](https://www.linkedin.com/in/lilivalgo-data-engineer/) · [X](https://twitter.com/LiliValGo)

# Awesome-Data-Workflow-Orchestration

## Top Data Workflow Orchestration Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on DAG Schedulers, Asset-Centric Data Orchestrators, Event-Driven Declarative Pipelines, Durable Distributed Workflows & ML/ETL Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Workflow Orchestration**. These tools schedule, coordinate, retry, and monitor multi-step data engineering, analytics, and machine learning pipelines—managing task dependencies, backfills, sensor triggers, data-asset lineage, and dynamic compute provisioning across hybrid clouds and Kubernetes.



**Examples** include Databricks Workflows (Lakeflow Jobs), Astronomer (Managed Airflow), Dagster+ (Dagster Cloud), Prefect Cloud, dbt Cloud, Mage Pro, Kestra Cloud, Temporal Cloud, Shipyard, and Matillion (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Pythonic & asset-centric data orchestrators (`Apache Airflow`, `Dagster`, `Prefect`, `Mage`), declarative & event-driven YAML orchestrators (`Kestra`, `Argo Workflows`, `Windmill`, `n8n`), durable & ML-focused workflow engines (`Temporal`, `Flyte`, `Metaflow`, `Kubeflow Pipelines`), and classic enterprise & Hadoop/JVM schedulers (`Luigi`, `Apache DolphinScheduler`, `Rundeck`, `Apache Oozie`) — ideal for data engineers, analytics engineers, and platform teams building sovereign orchestration stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Workflows (Lakeflow Jobs)](https://databricks.com)** | Managed multi-task orchestration service built directly into the Databricks Data Intelligence Platform, coordinating notebooks, SQL queries, dbt tasks, DLT pipelines, and ML jobs with Unity Catalog lineage. | ~$0.35–$0.45+/DBU (Serverless Jobs; varies by cloud & tier) | 14-day free trial (with trial credits); Free Community Edition for learning (single-node cluster) | $190B valuation / $7B+ ARR |
| **[Temporal Cloud](https://temporal.io)** | Managed durable execution platform guaranteeing fault-tolerant, stateful workflow completion for long-running data pipelines, microservices, and AI agent orchestration. | Pay-as-you-go ($0 base fee); Essentials starts at $100/mo | $150 in free credits (valid for 90 days) | $12.55B valuation / $250M+ ARR |
| **[dbt Cloud (dbt Labs)](https://getdbt.com)** | Managed analytics engineering control plane scheduling Slim CI builds, incremental SQL/Python transformations, data tests, and semantic layer refreshes. | Starts at $100/developer seat/mo (Starter, up to 5 seats) | Free forever Developer plan: 1 seat, 1 project, 3,000 successful model builds/mo | $4.2B valuation / $100M+ ARR |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native data integration and orchestration suite offering visual ETL/ELT pipeline workflows, conditional branching, and pushdown warehouse execution. | Credit-based; entry-level team deployments start ~$30,000/yr | 14-day free trial with 500 free usage credits | $1.5B valuation / ~$90.1M annual revenue |
| **[Astronomer (Astro)](https://astronomer.io)** | Enterprise managed Apache Airflow platform featuring cloud-native DAG orchestration, Astro CLI preview environments, worker autoscaling, and deep pipeline observability. | Starts at $0.35/hr per deployment + $0.13/hr worker compute (Developer) | 14-day free trial with initial credits (basic workspace & lower-tier workers) | ~$778M valuation / ~$39.5M ARR |
| **[Prefect Cloud](https://prefect.io)** | Modern workflow orchestration control plane enabling event-driven Python data pipelines, hybrid work-pool execution, real-time state tracking, and automated failure alerts. | Starts at ~$100/mo (Starter, up to 3 seats, ~20 deployments) | Free forever Hobby tier: 2 users, 5 deployments, 500 serverless compute min/mo | ~$128M valuation / ~$13M–$14M ARR |
| **[Dagster+ (Dagster Cloud)](https://dagster.io)** | Asset-centric cloud orchestration platform providing declarative data asset lineage, serverless/hybrid execution, ephemeral Git branch deployments, and built-in data quality visibility. | Starts at $10/mo base fee + usage (Solo, 1 user, 1 code location) | 30-day free trial on paid tiers (OSS core is free to self-host) | ~$108M–$133M valuation / ~$7.2M–$13.9M ARR |
| **[Mage Pro](https://mage.ai)** | Hosted hybrid notebook-and-pipeline data engineering platform combining interactive Python/SQL blocks with scheduled DAG orchestration, streaming pipelines, and Git sync. | Starts at $29/mo + execution minutes (Starter, 1 seat, 50 AI credits/mo) | Free self-hosted OSS ($0); Mage Pro has no permanent cloud free tier | ~$50M–$100M est. valuation / ~$1M–$9M est. ARR |
| **[Kestra Cloud](https://kestra.io)** | Managed edition of the declarative YAML orchestrator uniting event-driven triggers, hundreds of data/cloud plugins, and multi-tenant enterprise governance. | Usage-based (task runs & compute time; custom quote) | 14-day free trial for Kestra Cloud (OSS Kestra Core is free to self-host) | $36M total funding raised (valuation & ARR undisclosed) |
| **[Shipyard](https://shipyardapp.com)** | Low-code cloud data orchestration platform linking Fivetran, dbt, Snowflake, Slack, and custom Python/Bash scripts into automated multi-vendor data workflows. | Starts at ~$300/mo (tiered flat-rate) | 30-day free trial (no credit card required) | ~$1.3M est. valuation / ~$144K est. ARR |



## Open-Source GitHub Projects



- **[Apache Airflow](https://github.com)**  

  The industry-standard open-source platform to programmatically author, schedule, and monitor complex data engineering and ML pipelines as Python DAGs with 1,000+ provider integrations.



- **[Dagster](https://github.com)**  

  Modern asset-oriented data orchestrator built for data and ML engineering, modeling tables, reports, and models as software-defined assets with built-in lineage, partitioning, and testing.



- **[Prefect](https://github.com)**  

  Pythonic workflow orchestration engine turning standard Python functions into observable, resilient data pipelines with dynamic task mapping, caching, and event triggers.



- **[Kestra](https://github.com)**  

  Language-agnostic, event-driven declarative YAML workflow orchestrator boasting hundreds of built-in plugins for databases, dbt, Airbyte, Spark, Docker, and Python/R scripts.



- **[Temporal](https://github.com)**  

  Open-source durable execution engine persisting complete workflow state across crashes, network partitions, and long-running retries using native Go, Python, TypeScript, and Java SDKs.



- **[Mage (`mage-ai`)](https://github.com)**  

  Open-source hybrid notebook and data pipeline tool allowing engineers to build, test, and schedule modular Python, SQL, and R blocks with real-time data previews.



- **[Argo Workflows](https://github.com)**  

  CNCF-graduated container-native workflow engine for Kubernetes orchestrating parallel DAGs and step-based data/ML pipelines where every step runs in an isolated container.



- **[Flyte (Union.ai)](https://github.com)**  

  Scalable, Kubernetes-native workflow and ML orchestration platform featuring strongly typed Python tasks, isolated container execution, memoization caching, and data lineage.



- **[Windmill](https://github.com)**  

  High-performance open-source developer platform and workflow engine turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled DAGs, webhook flows, and internal UIs.



- **[Apache DolphinScheduler](https://github.com)**  

  Distributed, decentralized open-source workflow scheduler featuring a drag-and-drop visual DAG designer, multi-tenant resource management, and native Spark/Flink/Hive/SQL tasks.



- **[Metaflow (Netflix)](https://github.com)**  

  Human-centric data science and ML orchestration framework simplifying local-to-cloud execution, automatic artifact versioning, and elastic GPU/CPU scaling.



- **[Kubeflow Pipelines](https://github.com)**  

  Kubernetes-native platform for building, deploying, and tracking portable, scalable end-to-end machine learning and data preparation DAGs.



- **[Luigi (Spotify)](https://github.com)**  

  Classic, battle-tested Python package built by Spotify for stitching together long-running batch pipelines, Hadoop/Spark jobs, and atomic file-target dependency resolution.



- **[n8n](https://github.com)**  

  Extensible workflow automation platform featuring 400+ pre-built SaaS and database nodes for event-driven webhooks, API orchestration, and operational data workflows.



- **[Rundeck](https://github.com)**  

  Open-source runbook automation and job scheduling platform providing self-service operational workflows, RBAC, and scheduled batch execution across hybrid nodes.



- **[DBT Core (`dbt-labs/dbt-core`)](https://github.com)** & **[SQLMesh](https://github.com)**  

  SQL-first transformation orchestrators resolving model dependency DAGs, incremental materializations, and automated data tests inside analytical warehouses.



- **[Apache Hop](https://github.com)**  

  Metadata-driven, visual open-source data orchestration and ETL platform featuring graphical workflow and pipeline designers with lifecycle management.



### Additional Strong Open-Source Options



- **[OpenLineage](https://github.com)** and **[Marquez](https://github.com)** for capturing standardized cross-orchestrator dataset and column lineage across Airflow, Dagster, Spark, and dbt.

- **[Celery](https://github.com)** and **[Hatchet](https://github.com)** for distributed task queues and high-throughput, low-latency background workflow execution.

- **[Ofelia](https://github.com)** and **[Dkron](https://github.com)** for lightweight, fault-tolerant distributed cron job scheduling across Docker and cloud clusters.

- **[Prometheus](https://github.com)** + **[Grafana](https://github.com)** for monitoring DAG run durations, task failure rates, worker queue depth, and SLA misses.

- Many community **Airflow / Dagster / Kestra Kubernetes Helm Charts** with autoscaling workers (`KEDA` / `CeleryExecutor` / `KubernetesExecutor`).



**Frameworks for building custom systems**: Combine **Dagster / Apache Airflow / Kestra** (core data DAG & asset orchestration), **Temporal** (durable stateful microservice & retry workflows), **dbt Core / SQLMesh** (in-warehouse SQL DAGs), **OpenLineage + Marquez** (end-to-end lineage), and **Grafana + Prometheus** (SLA observability) for a sovereign Data Workflow Orchestration stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

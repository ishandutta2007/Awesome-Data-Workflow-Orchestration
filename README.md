![Awesome Data Workflow Orchestration Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Workflow Orchestration

## 🌐 Top Data Workflow Orchestration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on DAG Schedulers, Asset-Centric Data Orchestrators, Event-Driven Declarative Pipelines, Durable Distributed Workflows & ML/ETL Automation*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Workflow Orchestration**. These tools schedule, coordinate, retry, and monitor multi-step data engineering, analytics, and machine learning pipelines—managing task dependencies, backfills, sensor triggers, data-asset lineage, and dynamic compute provisioning across hybrid clouds and Kubernetes.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global workflow and data orchestration market is estimated at **$14B–$22B in 2026** (growing at a **20%–35% CAGR**), propelled by cloud data warehouse adoption, real-time analytics, and AI/ML pipeline automation. The sector is **hybrid in structure**: **moderately fragmented at the developer and open-source layer** (with specialized tools like Airflow, Dagster, Prefect, Kestra, and Temporal competing on developer ergonomics), while **increasingly concentrated at the enterprise platform layer** as hyperscalers and unified data/AI giants (such as Databricks Lakeflow) bundle native orchestration into broader data intelligence suites.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Extensible workflow automation platform featuring 400+ pre-built SaaS and database nodes for event-driven webhooks, API orchestration, and operational data workflows.

- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  The industry-standard open-source platform to programmatically author, schedule, and monitor complex data engineering and ML pipelines as Python DAGs with 1,000+ provider integrations.

- **[Kestra](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Language-agnostic, event-driven declarative YAML workflow orchestrator boasting hundreds of built-in plugins for databases, dbt, Airbyte, Spark, Docker, and Python/R scripts.

- **[Temporal](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Open-source durable execution engine persisting complete workflow state across crashes, network partitions, and long-running retries using native Go, Python, TypeScript, and Java SDKs.

- **[Prefect](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Pythonic workflow orchestration engine turning standard Python functions into observable, resilient data pipelines with dynamic task mapping, caching, and event triggers.

- **[Windmill](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  High-performance open-source developer platform and workflow engine turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled DAGs, webhook flows, and internal UIs.

- **[Luigi (Spotify)](https://github.com/spotify/luigi)** [![GitHub_Stars](https://img.shields.io/github/stars/spotify/luigi?style=social&color=white)](https://github.com/spotify/luigi/stargazers)  
  Classic, battle-tested Python package built by Spotify for stitching together long-running batch pipelines, Hadoop/Spark jobs, and atomic file-target dependency resolution.

- **[Argo Workflows](https://github.com/argoproj/argo-workflows)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-workflows?style=social&color=white)](https://github.com/argoproj/argo-workflows/stargazers)  
  CNCF-graduated container-native workflow engine for Kubernetes orchestrating parallel DAGs and step-based data/ML pipelines where every step runs in an isolated container.

- **[Dagster](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern asset-oriented data orchestrator built for data and ML engineering, modeling tables, reports, and models as software-defined assets with built-in lineage, partitioning, and testing.

- **[Apache DolphinScheduler](https://github.com/apache/dolphinscheduler)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/dolphinscheduler?style=social&color=white)](https://github.com/apache/dolphinscheduler/stargazers)  
  Distributed, decentralized open-source workflow scheduler featuring a drag-and-drop visual DAG designer, multi-tenant resource management, and native Spark/Flink/Hive/SQL tasks.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  SQL-first transformation orchestrator resolving model dependency DAGs, incremental materializations, and automated data tests inside analytical warehouses.

- **[Kedro](https://github.com/kedro-org/kedro)** [![GitHub_Stars](https://img.shields.io/github/stars/kedro-org/kedro?style=social&color=white)](https://github.com/kedro-org/kedro/stargazers)  
  Python framework for creating reproducible, maintainable, and modular data science and data engineering pipelines with built-in data catalog abstractions.

- **[Metaflow (Netflix)](https://github.com/Netflix/metaflow)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers)  
  Human-centric data science and ML orchestration framework simplifying local-to-cloud execution, automatic artifact versioning, and elastic GPU/CPU scaling.

- **[Apache SeaTunnel](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  Distributed, high-performance data integration and orchestration platform supporting batch and streaming synchronization across 100+ connectors.

- **[Mage (`mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Open-source hybrid notebook and data pipeline tool allowing engineers to build, test, and schedule modular Python, SQL, and R blocks with real-time data previews.

- **[Hatchet](https://github.com/hatchet-dev/hatchet)** [![GitHub_Stars](https://img.shields.io/github/stars/hatchet-dev/hatchet?style=social&color=white)](https://github.com/hatchet-dev/hatchet/stargazers)  
  Distributed, fault-tolerant task queue and workflow engine designed for high-throughput, low-latency background data and AI workloads.

- **[Rundeck](https://github.com/rundeck/rundeck)** [![GitHub_Stars](https://img.shields.io/github/stars/rundeck/rundeck?style=social&color=white)](https://github.com/rundeck/rundeck/stargazers)  
  Open-source runbook automation and job scheduling platform providing self-service operational workflows, RBAC, and scheduled batch execution across hybrid nodes.

- **[ZenML](https://github.com/zenml-io/zenml)** [![GitHub_Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible MLOps framework for building portable, production-ready ML and data pipelines that run seamlessly on Airflow, Kubeflow, or Kubernetes.

- **[Dagu](https://github.com/dagu-org/dagu)** [![GitHub_Stars](https://img.shields.io/github/stars/dagu-org/dagu?style=social&color=white)](https://github.com/dagu-org/dagu/stargazers)  
  Lightweight, zero-dependency, single-binary cron & DAG workflow engine with a built-in web UI and declarative YAML pipeline definitions.

- **[Kubeflow Pipelines](https://github.com/kubeflow/pipelines)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/pipelines?style=social&color=white)](https://github.com/kubeflow/pipelines/stargazers)  
  Kubernetes-native platform for building, deploying, and tracking portable, scalable end-to-end machine learning and data preparation DAGs.

- **[SQLMesh](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation SQL transformation and data pipeline framework with virtual data environments, column-level lineage, and state-aware scheduling.

- **[Apache Hop](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Metadata-driven, visual open-source data orchestration and ETL platform featuring graphical workflow and pipeline designers with lifecycle management.

### 🧩 Additional Open-Source Ecosystem Tools

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** & **[Marquez](https://github.com/MarquezProject/marquez)** for capturing standardized cross-orchestrator dataset and column lineage across Airflow, Dagster, Spark, and dbt.
- **[Celery](https://github.com/celery/celery)** for distributed Python task queues and background job execution.
- **[Ofelia](https://github.com/mcuadros/ofelia)** & **[Dkron](https://github.com/distribworks/dkron)** for lightweight, fault-tolerant distributed cron job scheduling across Docker and cloud clusters.
- **[Prometheus](https://github.com/prometheus/prometheus)** + **[Grafana](https://github.com/grafana/grafana)** for monitoring DAG run durations, task failure rates, worker queue depth, and SLA misses.
- Many community **Airflow / Dagster / Kestra Kubernetes Helm Charts** with autoscaling workers (`KEDA` / `CeleryExecutor` / `KubernetesExecutor`).

**Frameworks for building custom systems**: Combine **Dagster / Apache Airflow / Kestra** (core data DAG & asset orchestration), **Temporal** (durable stateful microservice & retry workflows), **dbt Core / SQLMesh** (in-warehouse SQL DAGs), **OpenLineage + Marquez** (end-to-end lineage), and **Grafana + Prometheus** (SLA observability) for a sovereign Data Workflow Orchestration stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Workflow-Orchestration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Workflow-Orchestration&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Workflow Orchestration**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering & MLOps network

☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

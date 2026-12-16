![Awesome Data Developer Tooling Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Focus-Data%20Engineering%20%26%20SQL-0ea5e9?style=flat-square" alt="Data Engineering"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Developer Tooling

**Curated List of Top Data Engineering SaaS Platforms & Open-Source GitHub Projects**  
*Focused on SQL & Data Transformation Frameworks, Local-First Data IDEs, Cloud Dev Environments, AI Coding Assistants, SQL Linters & Containerized Data Workflows*  

**Last updated: December 2026**

This repository tracks the best **SaaS platforms** and **open-source projects** for **Data Developer Tooling**. These tools accelerate the daily inner-loop workflow of data engineers, analytics engineers, and platform teams—providing modular SQL/Python transformation frameworks, stateful CI/CD environment virtualization, local-first database GUIs, reactive notebooks, AI-assisted SQL/Python IDEs, API clients, and reproducible containerized data sandboxes.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global data developer tooling and analytics engineering market is estimated at **$20B+ annually** and growing rapidly, propelled by AI-native coding assistants, cloud lakehouse adoption, and local-first analytical engines. The sector is **moderately fragmented** across specialized workflow niches (SQL transformation, reactive notebooks, local database GUIs, and containerized dev environments), though recent consolidation (e.g., Fivetran acquiring Tobiko Data and merging with dbt Labs) shows growing platform convergence around end-to-end data pipelines.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Paid Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Developer Tools & Asset Bundles](https://databricks.com)** | Unified developer workflow suite featuring Databricks Connect, VS Code/JetBrains extensions, CLI, and declarative Asset Bundles for CI/CD across notebooks, jobs, and Delta Live Tables. | **$0.10–$0.15/DBU** (Jobs compute), **$0.22/DBU** (SQL Classic/Pro), **$0.70/DBU** (SQL Serverless) | **Free Edition:** $0 forever, serverless-only, quota-limited environment for learning; **Free Trial:** up to $400 promotional credits (personal email trials capped at 50 DBUs/hr, CPU-only). | **$190B** valuation ($7B+ revenue run-rate) |
| **[Cursor](https://cursor.com)** | AI-first code editor built on VS Code featuring multi-file codebase indexing, inline SQL/Python generation, and terminal agent workflows widely adopted by data engineers. | **$8/month** (Plus) or **$30/month** (Premium) | **Hobby Plan:** $0 forever with limited basic tab completions and limited Agent/Chat requests; includes a **14-day trial** of advanced features on signup. | **$60B** acquisition valuation ($4B+ ARR) |
| **[GitHub Codespaces](https://github.com)** | Cloud-hosted, pre-configured Dev Container environments allowing data teams to spin up standardized Python, Spark, dbt, and DuckDB workspaces in seconds from any browser or VS Code. | **$0.18/hour** (2-core), **$0.36/hour** (4-core), **$0.07/GB-month** storage | **GitHub Free:** 120 core hours/month (60 clock hours on 2-core) and 15 GB-months storage; **GitHub Pro:** 180 core hours/month and 20 GB-months storage. | **$7.5B** acquisition valuation (Microsoft Cloud: $214B+ rev) |
| **[Postman](https://postman.com)** | Collaborative API development and testing platform used by data engineers to inspect REST/GraphQL ingestion endpoints, mock webhooks, and automate API tests. | **$9/user/month** (Solo, billed annually) or **$19/user/month** (Team, billed annually) | **Free Plan:** 1 user only, up to 5 integrations, 100 AI credits, and ~10,000 monthly Postman API/cloud resource calls. | **$5.6B** peak valuation ($270M–$310M+ ARR) |
| **[dbt Cloud (dbt Labs)](https://getdbt.com)** | Managed cloud IDE, CI/CD job scheduler, semantic layer, and documentation workspace for developing, testing, and deploying modular SQL and Python data transformations. | **$100/seat/month** (Starter plan, up to 5 developer seats) | **Developer Plan:** $0 forever for 1 developer seat, 1 project, and up to **3,000 successful models built per month**. | **$4.2B** valuation ($100M+ ARR; merged with Fivetran) |
| **[Docker Desktop & Docker Hub](https://docker.com)** | Industry-standard containerization toolkit enabling data developers to run local databases, Kafka brokers, Airflow stacks, and reproducible ETL containers identically across laptops and cloud. | **$9/user/month** (Pro, billed annually) or **$11/user/month** (monthly) | **Personal Plan:** $0 forever for individuals, educators, and small businesses (<250 employees and <$10M annual revenue); 1 private repo, 200 image pulls per 6 hours. | **$2.1B** valuation ($100M–$500M+ est. revenue) |
| **[Hex](https://hex.tech)** | Collaborative polyglot analytics workspace combining chained SQL and Python cells, reactive dependency graphs, AI code assistance, and interactive published data apps. | **~$36/editor/month** (Professional) or **~$75/editor/month** (Team) | **Community Plan:** $0 forever, ~4GB RAM / 0.5 CPU compute profile, up to 5 projects/apps, 7-day version history, and restricted monthly AI credits. | **$1.2B** valuation ($20M–$42M+ ARR) |
| **[Deepnote](https://deepnote.com)** | Cloud-native collaborative data science and SQL notebook workspace featuring real-time multiplayer editing, native warehouse connectors, and instant dashboard publishing. | **$39/editor/month** (Team, billed annually) or **$49/editor/month** (monthly) | **Free Plan:** $0 forever, up to 5 active projects, up to 3 editors, unlimited Basic machine hours (5 GB RAM, 2 vCPU), 7-day revision history, and limited AI calls. | **~$96M** est. valuation (~$3.9M–$4.3M est. ARR) |
| **[Tobiko Cloud (Managed SQLMesh)](https://tobikodata.com)** | Enterprise transformation and virtual data environment platform enabling column-level lineage, zero-copy CI/CD plan previews, and multi-warehouse SQL optimization. | **Platform fee + pay-as-you-go consumption** (custom quote via sales) | **No public free tier** for Tobiko Cloud; **SQLMesh OSS** is free forever (Apache 2.0) for self-hosted CLI workflows. | **$21.8M** raised (acquired by Fivetran) |
| **[GitKraken](https://gitkraken.com)** | Cross-platform visual Git client, CLI, and pull-request collaboration suite simplifying branch management, interactive rebasing, and merge conflict resolution for data repositories. | **$5/seat/month** (Pro, billed annually) | **Free Plan:** $0 forever for local and public/open-source repos only (no private repos); includes a **14-day Pro trial** on signup. | **~$10M–$15M** est. annual revenue |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[uv (`astral-sh/uv`)](https://github.com/astral-sh/uv)** [![GitHub Repo stars](https://img.shields.io/github/stars/astral-sh/uv?style=social&color=white)](https://github.com/astral-sh/uv/stargazers)  
  ⚡ Ultra-fast Rust-powered Python package and project manager, replacing `pip`, `pip-tools`, and `virtualenv` in modern data engineering workflows.

- **[Lazygit (`jesseduffield/lazygit`)](https://github.com/jesseduffield/lazygit)** [![GitHub Repo stars](https://img.shields.io/github/stars/jesseduffield/lazygit?style=social&color=white)](https://github.com/jesseduffield/lazygit/stargazers)  
  🌿 Blazing-fast terminal UI for Git staging, interactive rebasing, cherry-picking, and diff inspection—ideal for rapid GitOps workflows in SSH and terminal environments.

- **[Hoppscotch (`hoppscotch/hoppscotch`)](https://github.com/hoppscotch/hoppscotch)** [![GitHub Repo stars](https://img.shields.io/github/stars/hoppscotch/hoppscotch?style=social&color=white)](https://github.com/hoppscotch/hoppscotch/stargazers)  
  🔌 Fast, open-source API development ecosystem for testing REST, GraphQL, and WebSocket data ingestion endpoints.

- **[Cline (`cline/cline`)](https://github.com/cline/cline)** [![GitHub Repo stars](https://img.shields.io/github/stars/cline/cline?style=social&color=white)](https://github.com/cline/cline/stargazers)  
  🤖 Autonomous open-source AI coding agent for VS Code capable of editing multi-file data pipelines, running CLI commands, and querying local databases.

- **[LocalStack (`localstack/localstack`)](https://github.com/localstack/localstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers)  
  ☁️ Fully functional local AWS cloud emulator enabling data engineers to develop and test S3 data lakes, Glue catalogs, Kinesis streams, and Lambda ETL jobs offline with zero cloud spend.

- **[DBeaver (`dbeaver/dbeaver`)](https://github.com/dbeaver/dbeaver)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbeaver/dbeaver?style=social&color=white)](https://github.com/dbeaver/dbeaver/stargazers)  
  🗄️ Universal open-source multi-platform database GUI and SQL IDE supporting 100+ databases (PostgreSQL, Snowflake, BigQuery, ClickHouse, DuckDB, Spark) with ER diagrams and data editors.

- **[Ruff (`astral-sh/ruff`)](https://github.com/astral-sh/ruff)** [![GitHub Repo stars](https://img.shields.io/github/stars/astral-sh/ruff?style=social&color=white)](https://github.com/astral-sh/ruff/stargazers)  
  🦀 Extremely fast Python linter and code formatter written in Rust, essential for keeping PySpark, dbt Python models, and Airflow DAGs clean.

- **[Bruno (`usebruno/bruno`)](https://github.com/usebruno/bruno)** [![GitHub Repo stars](https://img.shields.io/github/stars/usebruno/bruno?style=social&color=white)](https://github.com/usebruno/bruno/stargazers)  
  🐶 Fast, Git-friendly, offline-first API client storing REST/GraphQL collections as plain-text Bru files inside version control.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  🌬️ Industry-standard open-source platform to programmatically author, schedule, and monitor complex data workflows and ETL pipelines.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  🦆 Blazing-fast in-process analytical SQL database serving as the ultimate local development engine for testing Parquet, Iceberg, JSON, and warehouse SQL queries on a laptop in milliseconds.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  🐻‍❄️ Lightning-fast DataFrame library for Rust and Python built on Apache Arrow, ideal for local data transformations and memory-efficient ETL.

- **[Continue (`continuedev/continue`)](https://github.com/continuedev/continue)** [![GitHub Repo stars](https://img.shields.io/github/stars/continuedev/continue?style=social&color=white)](https://github.com/continuedev/continue/stargazers)  
  🧠 Leading open-source AI code assistant for VS Code and JetBrains connecting local (Ollama) or frontier LLMs directly to SQL schemas, dbt models, and terminal workflows.

- **[Podman (`containers/podman`)](https://github.com/containers/podman)** [![GitHub Repo stars](https://img.shields.io/github/stars/containers/podman?style=social&color=white)](https://github.com/containers/podman/stargazers)  
  🦭 Daemonless, open-source container engine for developing, managing, and running OCI containers and local data stacks with minimal overhead.

- **[marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub Repo stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  📓 Reactive, reproducible Python and SQL notebook stored as pure `.py` files—eliminating hidden state, enabling clean Git pull requests, and deploying as interactive data apps.

- **[Beekeeper Studio (`beekeeper-studio/beekeeper-studio`)](https://github.com/beekeeper-studio/beekeeper-studio)** [![GitHub Repo stars](https://img.shields.io/github/stars/beekeeper-studio/beekeeper-studio?style=social&color=white)](https://github.com/beekeeper-studio/beekeeper-studio/stargazers)  
  🐝 Modern, sleek open-source SQL editor and database manager supporting PostgreSQL, MySQL, SQLite, SQL Server, Redshift, CockroachDB, and DuckDB.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub Repo stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  🏗️ Cloud-native, asset-centric data orchestrator with `dagster dev` local-first CLI for building, testing, and observing data pipelines.

- **[Pre-commit (`pre-commit/pre-commit`)](https://github.com/pre-commit/pre-commit)** [![GitHub Repo stars](https://img.shields.io/github/stars/pre-commit/pre-commit?style=social&color=white)](https://github.com/pre-commit/pre-commit/stargazers)  
  🪝 Multi-language Git hook manager essential for running `sqlfluff`, `ruff`, `dbt-checkpoint`, and secret scanners automatically before every data repository commit.

- **[JupyterLab (`jupyterlab/jupyterlab`)](https://github.com/jupyterlab/jupyterlab)** [![GitHub Repo stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  🔬 Extensible web-based interactive development environment for notebooks, code, and data exploration.

- **[DevPod (`loft-sh/devpod`)](https://github.com/loft-sh/devpod)** [![GitHub Repo stars](https://img.shields.io/github/stars/loft-sh/devpod?style=social&color=white)](https://github.com/loft-sh/devpod/stargazers)  
  📦 Client-only open-source alternative to GitHub Codespaces that spins up reproducible `devcontainer.json` data workspaces on any local Docker machine, Kubernetes cluster, or cloud VM.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  🧱 The industry-standard open-source analytics engineering CLI enabling data teams to transform warehouse data using modular SQL, Jinja templating, automated schema tests, and DAG lineage.

- **[pgcli (`dbcli/pgcli`)](https://github.com/dbcli/pgcli)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbcli/pgcli?style=social&color=white)](https://github.com/dbcli/pgcli/stargazers)  
  🐘 Command-line interface for Postgres with auto-completion and syntax highlighting.

- **[SQLFluff (`sqlfluff/sqlfluff`)](https://github.com/sqlfluff/sqlfluff)** [![GitHub Repo stars](https://img.shields.io/github/stars/sqlfluff/sqlfluff?style=social&color=white)](https://github.com/sqlfluff/sqlfluff/stargazers)  
  ✨ Dialect-flexible, modular open-source SQL linter and auto-formatter supporting ANSI, Snowflake, BigQuery, Databricks, Postgres, and dbt Jinja templates in CI/CD pipelines.

- **[SQLGlot (`tobymao/sqlglot`)](https://github.com/tobymao/sqlglot)** [![GitHub Repo stars](https://img.shields.io/github/stars/tobymao/sqlglot?style=social&color=white)](https://github.com/tobymao/sqlglot/stargazers)  
  🔄 Zero-dependency Python SQL parser, transpiler, optimizer, and AST engine capable of translating queries across 20+ warehouse dialects for local testing and lineage extraction.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub Repo stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  📊 Code-first business intelligence framework that turns SQL queries inside Markdown files into fast, version-controlled data apps.

- **[Ibis (`ibis-project/ibis`)](https://github.com/ibis-project/ibis)** [![GitHub Repo stars](https://img.shields.io/github/stars/ibis-project/ibis?style=social&color=white)](https://github.com/ibis-project/ibis/stargazers)  
  🦢 Portable Python dataframe library that compiles expressions to 20+ SQL and analytical backends including DuckDB, Polars, BigQuery, and Snowflake.

- **[Harlequin (`tconbeer/harlequin`)](https://github.com/tconbeer/harlequin)** [![GitHub Repo stars](https://img.shields.io/github/stars/tconbeer/harlequin?style=social&color=white)](https://github.com/tconbeer/harlequin/stargazers)  
  🃏 Fast, modern terminal-based SQL IDE built in Python with autocomplete, multi-tab query buffers, data catalog browser, and native adapters for DuckDB, Postgres, BigQuery, and Snowflake.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub Repo stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  🚚 Pythonic, lightweight open-source data ingestion library that embeds directly into Python scripts and notebooks with automatic schema inference, normalization, and state management.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub Repo stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  🧬 Next-generation open-source data transformation and modeling framework featuring SQL comprehension via SQLGlot, Virtual Data Environments (zero-copy dev/prod previews), and column-level lineage.

- **[Recce (`DataRecce/recce`)](https://github.com/DataRecce/recce)** [![GitHub Repo stars](https://img.shields.io/github/stars/DataRecce/recce?style=social&color=white)](https://github.com/DataRecce/recce/stargazers)  
  🔍 Open-source data validation and PR impact-review toolkit for dbt projects comparing row counts, schema changes, value distributions, and query diffs between dev and prod branches.

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Developer-Tooling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Developer-Tooling&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Developer Tooling**! 🙏  
If you found this curated list helpful for your data engineering or analytics workflow, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools via Pull Requests
- 📢 **Sharing** it with your data team and community

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

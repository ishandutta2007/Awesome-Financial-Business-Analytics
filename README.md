<p align="center">
  <img src="assets/banner.svg" alt="Awesome Financial & Business Analytics Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Business-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Financial-Business-Analytics?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Business-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📈 Awesome Financial & Business Analytics

> **Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
> *Focused on Financial BI & Executive Dashboards, FP&A, Multi-Entity Consolidation & Cash-Flow Analytics, Semantic Metric Layers, Code-First Management Packs, Embedded Analytics & OLAP Warehousing*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial & Business Analytics**. These Business Intelligence (BI) suites, financial reporting engines, semantic layers, and analytical databases transform General Ledger (GL), ERP, CRM, and billing data into real-time P&L, Balance Sheet, Cash Flow, cohort retention, unit economics (ARR, NRR, CAC, LTV), and multi-entity consolidation dashboards.

**Examples** include Google Looker & Looker Studio, Microsoft Power BI, Tableau (Salesforce), Sage Intacct, Syft Analytics (Xero), Datarails, Fathom, Jirav, Spotlight Reporting, and Reach Reporting.

**Open-source emphasis**: This section is heavily expanded with 30 major active projects for self-hosting—flagship BI & interactive dashboard platforms (Apache Superset, Metabase, Lightdash, Redash, Frappe Insights), BI-as-Code & GenBI reporting engines (Evidence, Wren AI, Malloy), universal semantic layers (Cube, dbt Core, MetricFlow), analytical OLAP engines & spreadsheet-BI hybrids (DuckDB, ClickHouse, Apache Doris, Trino, StarRocks, Grist, OpenBB), and open-source ERP/accounting/billing suites (Odoo, ERPNext, Firefly III, Lago, Akaunting)—ideal for CFOs, FP&A analysts, BI architects, and analytics engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS / Hosted Platforms](#-saas-hosted-platforms)
- [🚀 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Financial & Business Analytics / Business Intelligence** software market is estimated at **$35B–$45B+ annually** (2026), driven by cloud ERP adoption, real-time FP&A automation, and AI-assisted self-service analytics. The sector is **moderately fragmented**: horizontal enterprise BI is concentrated among mega-vendors (Microsoft Power BI, Salesforce Tableau, Google Looker), while specialized FP&A, multi-entity consolidation, and accounting-native reporting (Datarails, Fathom, Jirav, Syft, Spotlight) remain fragmented across mid-market and SMB niches.

---

## 💼 SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Looker & Looker Studio](https://google.com)** | Enterprise BI and semantic modeling platform powered by LookML enabling data teams to govern consistent financial metrics, embedded customer analytics, and self-service exploration. | **$9/user/project/mo** (Looker Studio Pro); **$5,000/mo** (Looker Standard, includes 10 Standard + 2 Developer users) | **Looker Studio:** $0 forever (unlimited reports, Google connectors, 1 email schedule/report, no simultaneous editing); **Looker:** Demo/POC only (no self-serve free tier) | **~$350B+ annual revenue** (Alphabet) |
| **[Microsoft Power BI](https://microsoft.com)** | Industry-benchmark enterprise Business Intelligence platform offering DAX financial modeling, Power Query ETL, paginated financial statements, and deep Excel/Microsoft 365 integration. | **$14/user/mo** (Power BI Pro, billed annually) | **$0 forever** (Power BI Desktop: 100+ data sources, local authoring, **1 GB** dataset limit, no cloud sharing or scheduled cloud refreshes) | **~$245B+ annual revenue** (Microsoft) |
| **[Tableau (by Salesforce)](https://tableau.com)** | Leading visual analytics and enterprise BI platform renowned for interactive executive dashboards, ad-hoc visual exploration, Tableau Pulse AI metrics, and Salesforce/ERP connectivity. | **$15/user/mo** Viewer, **$42/user/mo** Explorer, **$75/user/mo** Creator (billed annually; min. 1 Creator required) | **15-day free trial** (Tableau Cloud & Desktop; full creation, sharing, and data connection access) | **~$37.9B annual revenue** (Salesforce) |
| **[Sage Analytics (Sage Intacct Interactive Custom Report Writer & Planning)](https://sage.com)** | Cloud financial intelligence and visual analytics suite built into Sage Intacct delivering real-time multi-dimensional GL reporting, board books, and cash-flow dashboards. | **~$10,920–$12,000/year** (entry-level 1-user Core Financial Management; +$12,000+ implementation) | **No free tier or self-serve trial** (live guided demo only via Sage/certified partners) | **~$2.9B annual revenue** (Sage Group) |
| **[Syft Analytics (by Xero)](https://syftanalytics.com)** | Interactive financial analytics, multi-currency consolidation, and benchmarking platform transforming Xero, QuickBooks, and Sage ledger data into visual management reports. | **$23/mo** (Standard/Essential tier, single-currency) | **14-day free trial** (full reporting, forecasting, and consolidation dashboard access) | **~$1.1B+ annual revenue** (Xero; Syft acquired for $70M) |
| **[Datarails](https://datarails.com)** | Excel-native FP&A and financial analytics solution automating ERP/CRM data consolidation, variance analysis, and interactive web dashboards while preserving native Excel models. | **~$24,000/year** (entry-level; mid-market typically $35,000–$80,000/year, 2+ users, 1+ integration) | **No free tier or free trial** (sales-led demo only) | **~$100M+ valuation** ($50M+ raised) |
| **[Fathom](https://fathomhq.com)** | Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel spreadsheets. | **$59/mo** (Pro Starter, 1 company, unlimited users); **$67/mo** (Portfolio, up to 100 companies) | **14-day free trial** (full feature access with imported company data) | **~$20M+ est. annual revenue** |
| **[Jirav](https://jirav.com)** | All-in-one FP&A and financial analytics software uniting driver-based financial modeling, workforce planning, three-statement reporting, and executive KPI dashboards. | **$10,000/year** (SMB Starter, 1-year forecast); **$50/mo** (Accounting/CFO Partner Essentials) | **No free tier or free trial** (personalized demo only) | **~$15M+ est. annual revenue** ($30M+ raised) |
| **[Spotlight Reporting](https://spotlightreporting.com)** | Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting firms using Xero, QuickBooks, Sage, and custom KPI scorecards. | **$75/mo** (Business Plan, 1 organisation); **$295–$349/mo** (Advisor Starter, up to 10 orgs) | **14-day free trial** (no credit card required) | **~$10M+ est. annual revenue** |
| **[Reach Reporting](https://reachreporting.com)** | Visual financial reporting and automated live-data dashboard software enabling accountants and CFOs to build custom multi-entity financial statements and client board packs. | **$149/mo** (1 data connection, unlimited users) | **30-day free trial** (no credit card, multi-company); auto-downgrades to **$0/mo Free Version** (view-only, 24h sync, up to 5 members) | **~$5M+ est. annual revenue** |

---

## 🚀 Open-Source GitHub Projects

*Sorted by GitHub_Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation engine automating weekly CFO KPI digests, anomaly alerts, board-pack PDF generation, and cross-system financial data syncs.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source operational and real-time business metrics dashboard platform visualizing live payment volume, checkout conversion, and FinOps cloud spend alongside PostgreSQL/ClickHouse.

- **[OpenBB (`OpenBB-finance/OpenBB`)](https://github.com/OpenBB-finance/OpenBB)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenBB-finance/OpenBB?style=social&color=white)](https://github.com/OpenBB-finance/OpenBB/stargazers)  
  Premier open-source financial research and investment analytics workspace aggregating macroeconomic indicators, equity/FX fundamentals, and custom data connectors for corporate finance teams.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-grade open-source Business Intelligence and data exploration platform offering 40+ visualization types, SQL Lab, RBAC/row-level security, and high-concurrency caching.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP and accounting suite with multi-company financial statements, invoicing, expense analytics, and open PostgreSQL/XML-RPC access.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast open-source column-oriented OLAP database powering sub-second analytical aggregations over billions of financial transactions, billing events, and customer cohorts.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and analytics platform empowering finance and business teams to ask visual no-code questions, build interactive drill-down dashboards, and schedule automated email/Slack digests.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast open-source in-process analytical SQL database capable of querying millions of general ledger rows, Parquet files, and `.xlsx` financial workbooks in milliseconds.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Comprehensive open-source ERP suite featuring native multi-company financial statements (Trial Balance, P&L, Balance Sheet, Cash Flow), cost-center analytics, and open SQL/REST access.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Battle-tested open-source SQL query and dashboarding tool connecting to 50+ databases and APIs with parameterized financial queries, alerts, and scheduled refreshes.

- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com/firefly-iii/firefly-iii)** [![GitHub_Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social&color=white)](https://github.com/firefly-iii/firefly-iii/stargazers)  
  Self-hosted double-entry financial manager and reporting engine supporting budgets, multi-currency accounts, automated rules, and cash-flow visualizations.

- **[Marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Reactive open-source Python notebook environment enabling FP&A and data science teams to build interactive cohort retention, unit-economics, and Monte Carlo cash-flow apps.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data ingestion platform automatically syncing Xero, QuickBooks, NetSuite, Stripe, Salesforce, and PostgreSQL ledgers into analytical warehouses.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source Generative BI (GenBI) engine centered on a semantic Modeling Definition Language (MDL) enabling finance and executive teams to query financial databases in plain English with verifiable SQL.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance, real-time MPP analytical database designed for sub-second financial reporting, high-concurrency executive dashboards, and lakehouse analytics.

- **[JupyterLab (`jupyterlab/jupyterlab`)](https://github.com/jupyterlab/jupyterlab)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Extensible open-source interactive computing environment widely used by quantitative finance and FP&A teams for forecasting, sensitivity analysis, and reproducible financial modeling.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source SQL transformation framework codifying GAAP/IFRS Chart of Accounts rollups, multi-currency conversions, and SaaS unit economics in Git.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine enabling federated financial and business analytics across data lakes, PostgreSQL, MySQL, and enterprise warehouses without data movement.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation sub-second MPP OLAP database delivering real-time multi-table joins and materialized views for high-concurrency financial BI dashboards.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible and Python formulas, scenario modeling tables, granular ACLs, and dynamic financial analytics dashboards.

- **[Lago (`getlago/lago`)](https://github.com/getlago/lago)** [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and usage-based billing engine providing real-time ARR, MRR, invoice, and revenue-recognition data pipelines for SaaS finance teams.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software for small businesses featuring cash-flow tracking, P&L statements, expense categorization, and client/vendor analytics.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL over DuckDB, PostgreSQL, or Snowflake.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and financial metrics as self-service BI explorations without LookML lock-in.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight open-source Python data-load tool for building maintainable pipelines from Stripe, Xero, QuickBooks, and REST APIs into DuckDB, Snowflake, or BigQuery.

- **[xlwings (`xlwings/xlwings`)](https://github.com/xlwings/xlwings)** [![GitHub_Stars](https://img.shields.io/github/stars/xlwings/xlwings?style=social&color=white)](https://github.com/xlwings/xlwings/stargazers)  
  Open-source Python library bridging Microsoft Excel workbooks with live analytical databases and Python financial models for teams that prefer native Excel frontends.

- **[Malloy (`malloydata/malloy`)](https://github.com/malloydata/malloy)** [![GitHub_Stars](https://img.shields.io/github/stars/malloydata/malloy?style=social&color=white)](https://github.com/malloydata/malloy/stargazers)  
  Experimental open-source semantic data modeling and query language designed to express complex financial aggregations, nested subtotals, and time-series cohorts far more cleanly than raw SQL.

- **[MetricFlow (`dbt-labs/metricflow`)](https://github.com/dbt-labs/metricflow)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/metricflow?style=social&color=white)](https://github.com/dbt-labs/metricflow/stargazers)  
  Open-source semantic layer engine powering `dbt` metrics—standardizing financial KPIs, time-spine joins, and multi-dimensional rollups across BI tools.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down P&L, cash-flow, aging receivable, and sales margin dashboards.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source projects. Keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-Business-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-Business-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Financial & Business Analytics**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your finance, FP&A, and data engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This list is provided for informational purposes only. Pricing, free tier limits, and company valuations/revenues are subject to change—always verify directly with the respective vendor or repository.

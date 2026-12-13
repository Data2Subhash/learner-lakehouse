<div align="center">

<img src="assets/banner.png" alt="Learner Lakehouse" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white" alt="PySpark"> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake"> <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/Azure%20Key%20Vault-0078D4" alt="Azure Key Vault">

<sub>Case study 02 of 06 · Built by me · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> Reports could not run on the live app database without slowing it down, and every team needed one clean view of each learner.

## What I built

1. Copies about 120 tables from a read-only MySQL replica into Bronze.
2. Cleans them into Silver, then builds one row per learner in Gold.
3. Three schedules: busy tables several times a weekday, all tables each morning, static tables weekly.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Learner Lakehouse" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  M[(MySQL read replica)] -->|~120 tables| B[(Bronze)] --> S[(Silver)] --> G[(Gold: 1 row per learner)]
  KV[Azure Key Vault] -.secrets.-> M
  CFG[Config table] -.which tables.-> B
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Bookmark saved last** | The bookmark is written only after the data, so a rerun gives the same result. |
| **Hash every row** | An unchanged row writes nothing. |
| **Keep the raw copy** | A Silver rule can be fixed and rebuilt without asking the source again. |
| **Config table** | Adding a table is an insert, not a code change. |

## What I learned

> 💡 Loading by created date misses later edits such as refunds. I measured the gap and wrote the fix plan. I also read the run log, not just the green status.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Checkout Recovery Pipeline](https://github.com/Data2Subhash/checkout-recovery-pipeline) · [Hourly Payments Pipeline](https://github.com/Data2Subhash/hourly-payments-pipeline) · [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) · [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue) · [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>

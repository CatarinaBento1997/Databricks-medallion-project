# Databricks-medallion-project
# Online Retail – End-to-End Data Pipeline on Databricks

End-to-end data engineering project on **Databricks**, using a **medallion architecture** (bronze → silver → gold) on a real-world online retail dataset (~1M rows), with data quality checks, automated orchestration and alerting.

---

## 🎯 Objective

I built this project to learn Databricks and data engineering hands-on, taking the transformation and modelling logic I already apply in Power BI / Power Query and moving it **upstream** into a data platform, written in SQL.

The focus is not only on building tables, but on **data quality**: every layer is reconciled with the previous one, and the pipeline fails automatically if something is wrong.

---

## 📦 Dataset

**Online Retail II** (UCI Machine Learning Repository): transactions from a UK-based online retailer.

| | |
|---|---|
| Period | Dec 2009 – Dec 2011 |
| Raw rows | 1,067,371 |
| Columns | Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country |

**Data quality issues found during profiling:**

| Issue | Rows |
|---|---|
| Exact duplicates | 34,335 |
| Missing customer ID | 243,007 (~23%) |
| Missing description | 4,382 |
| Cancellations (invoices starting with "C") | 19,494 |
| Price ≤ 0 (stock adjustments) | 6,207 |
| Inconsistent text (case, trailing spaces) | e.g. `damaged` vs `Damaged` |
| Products with multiple descriptions | 1,212 |
| Customers linked to more than one country | 13 |

---

## 🏗️ Architecture

```
CSV ──► BRONZE ──► SILVER ──► GOLD (star schema) ──► Dashboard
        raw data    cleaned     dimensional model
```

### Gold – Star schema

```
                  dim_product (4,931)
                         │
dim_customer (5,943) ── fact_sales (1,027,017) ── dim_date (739)
                         │
                  dim_country (43)
```

---

## 🔄 Layers

### 🥉 Bronze – `bronze_online_retail`
Raw data loaded as-is from the source file. Kept **immutable** to allow traceability and reprocessing.

### 🥈 Silver – `silver_online_retail`
- Column names standardised (lowercase, no spaces)
- Data types fixed (e.g. `customer_id` from `13085.0` to `"13085"`)
- Missing customers set to `"Desconhecido"` (unknown) instead of being removed, since these are real sales
- Text cleaned with `TRIM` and `UPPER` on descriptions
- Every row classified in `transaction_type`:
  - `Cancelamento` (cancellation): invoice starts with "C"
  - `Ajuste` (stock adjustment): negative quantity without cancellation, or price ≤ 0
  - `Venda` (sale): all other rows
- `total_amount = quantity × price`
- Exact duplicates removed

### 🥇 Gold – Star schema

| Table | Grain | Key decisions |
|---|---|---|
| `fact_sales` | one row per invoice line | Includes **sales and cancellations** (net sales = SUM of all rows); stock adjustments excluded. Monetary values as `DECIMAL` |
| `dim_product` | one row per `stock_code` | Description = most frequent **in sales** (adjustment descriptions were internal notes such as `MISSING` or `WRONGLY CODED`); fallback to cancellations; tie-break by most recent. Implemented with `ROW_NUMBER()` |
| `dim_customer` | one row per `customer_id` | Country = most frequent per customer (tie-break by most recent), plus an **unknown member** (`Desconhecido`) |
| `dim_country` | one row per country | Name standardisation: `EIRE` → Ireland, `RSA` → South Africa, `Unspecified` → Desconhecido |
| `dim_date` | one row per day | **Continuous calendar** (`SEQUENCE` + `EXPLODE`), including days without sales |

> Technical names are in English; business values (e.g. transaction types) are in Portuguese, as the target audience of the dashboard is Portuguese-speaking.

---

## ✅ Data quality and validation

Every table is validated before the next step. Validations run inside the pipeline as **quality gates** using `assert_true()`: if a check fails, the job stops and an alert is sent.

| Check | Example |
|---|---|
| Row reconciliation | `fact_sales` rows = silver sales + cancellations (1,027,017) |
| Total reconciliation | `SUM(total_amount)` fact vs silver; difference < €0.02, due to rounding to `DECIMAL` |
| No duplicate keys | `COUNT(*) = COUNT(DISTINCT key)` in every dimension |
| Referential integrity | `LEFT JOIN` from the fact to each dimension → 0 orphan rows |
| Dynamic checks | dimension counts compared with the source, not with hard-coded numbers, so the checks don't fail when new data arrives |

Quality gates were tested by forcing a failure on purpose, to confirm that the job fails and the alert is received.

---

## ⚙️ Orchestration

Databricks **Job** with two dependent tasks:

```
[ silver ] ──► [ gold ]
```

- `gold` only runs if `silver` succeeds
- Email notification **on failure**
- Typical run time: silver ~51s, gold ~28s

---

## 📊 Dashboard

Databricks AI/BI dashboard built on top of the gold layer, with KPIs, monthly trend, month-over-month change (using `LAG`) and top 10 products (using `RANK`).

![Sales Insights dashboard](dashboard.png)

> Shipping fees (`POSTAGE`, `DOTCOM POSTAGE`) are excluded from the top 10, since they are not products. December 2011 is a partial month (data until the 9th).

---

## 💡 Lessons learned

- **`COUNT(DISTINCT *)` ignores rows containing NULLs.** My first duplicate count was 269,486 instead of 34,335.
- **Reconciliation catches logic errors.** A classification rule written with `AND` instead of `OR` was detected because the totals did not match the profiling numbers.
- **Never read from and write to the same table.** I accidentally overwrote the bronze layer and recovered it with **Delta Lake time travel** (`VERSION AS OF`).
- **One validation per cell.** With several statements in one notebook cell, some `assert_true` checks were not evaluated when running as a Job, so the job succeeded even with a failing check. Splitting them into separate cells fixed it.
- **A dimension must have one row per key.** Otherwise, the join with the fact table becomes many-to-many and inflates totals.

---

## 🚀 Next steps

- [X] Dashboard on top of the gold layer
- [ ] Split the gold notebook into one task per table, running in parallel, so that all failures are visible in a single run
- [ ] Staging tables, so the published tables are only replaced after the validations pass
- [ ] Rebuild the silver layer in PySpark
- [ ] Try Lakeflow Declarative Pipelines with expectations

---

## 🛠️ Tech stack

Databricks (Free Edition) · SQL · Delta Lake · Unity Catalog · Databricks Jobs · GitHub

## 📁 Repository structure

| Notebook | Content |
|---|---|
| `00_exploracao` | Data profiling and the reasoning behind each decision |
| `02_silver` | Cleaning and classification |
| `03_gold` | Star schema and quality gates |
| `04_dasboard_queries` | Queries created to build KPIs and Month over Month changes to present in the dashboard |
| `Online Retail - Sales Overview` | Dashboard Online Retail - Sales Overview |
| `jobs/online_retail_pipeline.yml` | Job definition (silver → gold, failure notifications) |

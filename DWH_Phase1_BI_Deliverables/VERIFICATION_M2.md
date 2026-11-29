# Milestone 2: verification

Checked on 2026-11-29 after refreshes R3 and R4 and the idempotency re-ingest. All outputs below are real output
from the running stack (shortened where marked).

## 1. Services

```
$ docker compose ps --format "table {{.Service}}\t{{.Status}}"
SERVICE        STATUS
airflow        Up 2 hours (healthy)
file-watcher   Up 2 hours (healthy)
grafana        Up 2 hours (healthy)
ingest-api     Up 20 minutes (healthy)
postgres       Up 2 hours (healthy)
```

`ingest-api` was restarted during Milestone 2 so that it picked up the new rejected-file naming (see section 8).

## 2. Airflow

```
$ curl -s -u airflow:airflow localhost:8080/api/v1/importErrors   -> import errors: 0
data_generator_dag   paused= False
sdi_phase1_pipeline  paused= False
sdi_phase1_pipeline  9 runs {'success': 9}
data_generator_dag   4 runs {'success': 4}
```

`sdi_phase1_pipeline` has 19 tasks: build_summary_tables, detect_files, dq_checks, ingest_hospital, ingest_master,
ingest_sales, **publish_bi_layer**, record_storage_metrics_final, record_storage_metrics_staging, run_analytical_queries,
stream_simulation, **time_bi_dashboard_queries**, transform_dims.extract_staging_increment, transform_dims.load_dim_date,
transform_dims.load_dim_medicine_scd2, transform_dims.load_other_dims, transform_facts.load_fact_hospital_demand,
transform_facts.load_fact_sales, validate_report.

## 3. BI serving layer (Postgres schema `bi`)

```
data_freshness           1
kpi_summary              1
medicine_velocity        189     (63 medicines x 3 periods)
refresh_history          9
sales_monthly            19,199
hospital_demand_monthly  30,240
sales_promo_monthly      44,820
```

Reconciliation of the latest run (`monitoring.dq_check_log`):

```
                       check_name                       | status |  expected  |   actual
--------------------------------------------------------+--------+------------+------------
 bi.sales_monthly transactions = fact_sales rows        | pass   | 556000     | 556000
 bi.sales_monthly net revenue = fact_sales              | pass   | 6703310.16 | 6703310.16
 bi.sales_monthly units = fact_sales                    | pass   | 664584     | 664584
 bi.sales_promo_monthly transactions = fact_sales rows  | pass   | 556000     | 556000
 bi.sales_promo_monthly net revenue = fact_sales        | pass   | 6703310.16 | 6703310.16
 bi.hospital_demand_monthly rows = fact_hospital_demand | pass   | 30240      | 30240
 bi.hospital_demand_monthly forecast = fact             | pass   | 6289571    | 6289571
 bi.hospital_demand_monthly unfulfilled = fact          | pass   | 2724       | 2724
 bi.medicine_velocity (All time) units = fact_sales     | pass   | 664584     | 664584
 bi.kpi_summary revenue = fact_sales                    | pass   | 6703310.16 | 6703310.16
 bi.data_freshness total rows = facts                   | pass   | 586240     | 586240
(11 rows)
```

All DQ checks ever logged: 10 runs, 417 checks, **0 failed**.

## 4. No duplicates, history kept

```
stg sales dup keys       0
stg hospital dup keys    0
fact_sales dup keys      0
fact_hospital dup keys   0
dim_medicine SCD2: 11 medicines with more than one price version
```

## 5. Dashboards

Every panel query of the 4 business dashboards was sent **through Grafana** (`/api/ds/query`, datasource `pg-bi`,
read-only user), with all filter values selected and the full time range:

```
$ .venv/Scripts/python milestone2/src/check_grafana_bi.py
00 SDI Overview (Home)  (variables: class=49 values, channel=3 values, region=4 values)
01 Hospital Forecast vs Actual & Unfulfilled Demand  (variables: class=49 values, region=4 values, hospital=12 values)
02 Channel Revenue Split & Gross Margin  (variables: class=49 values, channel=3 values, region=4 values)
03 Top 10 Fast vs Slow-Moving Cold Chain Medicines  (variables: class=49 values, channel=3 values, region=4 values, cold_chain=2 values)
63 business panel queries through Grafana: 0 errors, 0 empty

$ .venv/Scripts/python scripts/check_grafana_panels.py      (pipeline-monitoring dashboards)
37 panels, 0 errors, 0 empty
```

Panel query timing, logged by the Airflow task `time_bi_dashboard_queries` in the latest run (`monitoring.query_log`,
variant `bi`): **63 queries, median 16.9 ms, max 416.2 ms, 0 failures.**

## 6. Tests

```
$ .venv/Scripts/python -m pytest -q -p no:cacheprovider tests milestone2/tests
68 passed in 16.55s

$ docker compose exec airflow python -m pytest -q -p no:cacheprovider tests milestone2/tests
68 passed in 50.54s
```

## 7. Refreshes

Details, timings and before/after screenshots: [refresh_evidence.md](refresh_evidence.md).

| Run | fact_sales | fact_hospital_demand | Rows added | Net revenue | Latest sale |
|---|---:|---:|---:|---:|---|
| Initial load | 500,000 | 27,216 | 527,216 | $5,971,059 | 2025-12-31 |
| R1 (2026-01) | 514,000 | 27,972 | 14,756 | $6,153,401 | 2026-01-31 |
| R2 (2026-02) | 528,000 | 28,728 | 14,756 | $6,335,567 | 2026-02-28 |
| R3 (2026-03) | 542,000 | 29,484 | 14,756 | $6,517,523 | 2026-03-31 |
| R4 (2026-04) | 556,000 | 30,240 | 14,756 | $6,703,310 | 2026-04-30 |
| R4 re-run (re-ingest of processed files) | 556,000 | 30,240 | 0 | $6,703,310 | 2026-04-30 |

R3 and R4 were triggered by the file-watcher only (no manual DAG trigger) and took 183 s and 296 s from files landed
to dashboards updated.

## 8. Known issues / notes

* **Rejected side-file of R4.** The new naming `<file>__<batch_id>__rejected.csv` only became active after
  `ingest-api` was restarted. Before that restart, the re-ingest wrote its rejected file under the old name and so
  replaced the R4 side-file (110 rows). Nothing is lost in the database: all rejected rows of every batch, with their
  reasons, are in `staging.rejected_rows`. After the restart, two runs produced two separate files (checked).
* **Insight texts** on the dashboards are written when the dashboards are generated
  (`milestone2/src/build_bi_dashboards.py`). The numbers in the panels refresh automatically; the sentences are
  refreshed by re-running the generator.
* **Hospital demand per refresh** is small (756 rows a month), so hospital KPIs move only slightly between refreshes.

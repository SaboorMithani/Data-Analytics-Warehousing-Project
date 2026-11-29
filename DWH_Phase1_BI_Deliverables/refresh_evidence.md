# Refresh evidence (Milestone 2)

Each section is written by `milestone2/scripts/demo_refresh` (or `demo_reingest`) right after the run finished.

## Refresh R3 (2026-03)

Recorded 2026-11-29 10:43 UTC.

| Measure | Before | After |
|---|---:|---:|
| Refresh label | R2 (2026-02) re-run (no new data) | R3 (2026-03) |
| fact_sales rows | 528,000 | 542,000 |
| fact_hospital_demand rows | 28,728 | 29,484 |
| Net revenue (USD) | 6,335,567.15 | 6,517,522.90 |
| Units (packs) | 629,745 | 647,153 |
| Latest sale date | 2026-02-28 | 2026-03-31 |
| Latest demand month | 2026-02-01 | 2026-03-01 |
| Rejected rows (all time) | 12,172 | 12,321 |
| Master-data versions (SCD2 input) | 69 | 72 |
| Duplicate sales keys | 0 | 0 |

* Generator run `demo_refresh_20261129T103901`, pipeline run `watcher__20261129T103956`: **success** in 183 s (triggered by the file-watcher).
* Rows added: fact_sales +14,000, fact_hospital_demand +756; revenue +$181,955.75; rejected (injected bad rows) +149.
* Duplicate sales keys after the run: 0.

## Refresh R4 (2026-04)

Recorded 2026-11-29 10:50 UTC.

| Measure | Before | After |
|---|---:|---:|
| Refresh label | R3 (2026-03) | R4 (2026-04) |
| fact_sales rows | 542,000 | 556,000 |
| fact_hospital_demand rows | 29,484 | 30,240 |
| Net revenue (USD) | 6,517,522.90 | 6,703,310.16 |
| Units (packs) | 647,153 | 664,584 |
| Latest sale date | 2026-03-31 | 2026-04-30 |
| Latest demand month | 2026-03-01 | 2026-04-01 |
| Rejected rows (all time) | 12,321 | 12,470 |
| Master-data versions (SCD2 input) | 72 | 75 |
| Duplicate sales keys | 0 | 0 |

* Generator run `demo_refresh_20261129T104424`, pipeline run `watcher__20261129T104512`: **success** in 296 s (triggered by the file-watcher).
* Rows added: fact_sales +14,000, fact_hospital_demand +756; revenue +$185,787.26; rejected (injected bad rows) +149.
* Duplicate sales keys after the run: 0.

## Idempotency check: re-ingest of refresh_04

Recorded 2026-11-29 10:56 UTC.

| Measure | Before | After |
|---|---:|---:|
| Refresh label | R4 (2026-04) | R4 (2026-04) re-run (no new data) |
| fact_sales rows | 556,000 | 556,000 |
| fact_hospital_demand rows | 30,240 | 30,240 |
| Net revenue (USD) | 6,703,310.16 | 6,703,310.16 |
| Units (packs) | 664,584 | 664,584 |
| Latest sale date | 2026-04-30 | 2026-04-30 |
| Latest demand month | 2026-04-01 | 2026-04-01 |
| Rejected rows (all time) | 12,470 | 24,344 |
| Master-data versions (SCD2 input) | 75 | 75 |
| Duplicate sales keys | 0 | 0 |

* Re-ingested already-processed files of `refresh_04`: 05_pharmacy_sales_data__refresh_04_20261129T104431.csv, 06_hospital_demand_data__refresh_04_20261129T104431.csv.
* Pipeline run `watcher__20261129T105224`: **success**. Rows added: fact_sales +0, fact_hospital_demand +0 (expected 0: every row is rejected as 'duplicate PK already in staging'; +11,874 rejected rows logged).


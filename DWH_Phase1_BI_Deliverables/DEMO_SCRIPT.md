# Demo script: Phase 1 SDI Data Mart (about 10 minutes)

This guide shows the complete pipeline and the BI dashboards changing live after **two refreshes** (the live
refreshes will be R5 = May 2026 and R6 = June 2026; R3 and R4 are already loaded).

---

## 0. Before the teacher arrives (5 minutes earlier)

1. Open **Docker Desktop** and wait until the whale icon says *Engine running*.
2. Open **PowerShell** in the project folder and run:
   ```powershell
   .\milestone2\scripts\start_all.ps1
   ```
   Wait until it prints the 5 services as `healthy` and the list of URLs.
3. Check what the dashboards show right now:
   ```powershell
   .\milestone2\scripts\demo_status.ps1
   ```
   Note the numbers (fact rows, revenue, latest sale date). You will compare them after each live refresh.
4. Open these browser tabs, in this order:

   | Tab | URL | Login |
   |---|---|---|
   | 1. Grafana home (SDI Overview) | http://localhost:3000 | admin / admin |
   | 2. Hospital dashboard | http://localhost:3000/d/sdi-bi-hospital | |
   | 3. Channel dashboard | http://localhost:3000/d/sdi-bi-channel | |
   | 4. Fast/slow medicines | http://localhost:3000/d/sdi-bi-velocity | |
   | 5. Airflow | http://localhost:8080 (click **sdi_phase1_pipeline**, then the *Graph* view) | airflow / airflow |
   | 6. Batch ingestion monitor | http://localhost:3000/d/sdi-batch-ingestion | |

5. Keep the PowerShell window visible next to the browser (half screen each works well).

---

## 1. Introduction (1 minute), tab 1

**Say:** "Our project is Phase 1 of a pharmaceutical cold-chain data warehouse: the Sales & Demand Intelligence
mart. Airflow orchestrates everything: new data files are generated, a watcher picks them up, the pipeline validates
and loads them into Postgres staging, builds a star schema in DuckDB, publishes a BI layer, and these Grafana
dashboards refresh automatically every 10 seconds."

**Point at:** the top strip: *Last refresh*, *Refresh* label, *Latest sale date*, *Fact rows*. "This strip shows
exactly which load the dashboard is showing. Right now it shows R4, data up to April 2026."

---

## 2. The three business dashboards (3 minutes)

**Tab 2: Hospital Forecast vs Actual & Unfulfilled Demand**

* "Forecast/actual is **0.988**: every one of the 12 hospitals forecasts slightly *too low*, between 0.984 and
  0.993. Small, but systematic."
* "Demand fill rate is **99.96%**: only about 2,700 packs of more than 6.3 million were not served, concentrated at
  Pacific University Hospital and in NSAIDs and COX-2 inhibitors."
* Show a filter: choose **Hospital = Pacific University Hospital** in the dropdown; all panels change. Set it back
  to *All*.

**Tab 3: Channel Revenue Split & Gross Margin**

* "Retail brings **60%** of revenue, Hospital **23%**, E-commerce **17%**."
* "The interesting finding: gross margin is the **same 23.4% in every channel**. Prices are set per medicine, not per
  channel. So the channel *mix* decides profit, not channel profitability."
* Point at *Margin % vs discount % by promotion*: "Where margin really differs is promotions: **24.2%** with no
  promotion vs **15.8%** with the ONLINE10 discount."

**Tab 4: Top 10 Fast vs Slow-Moving Cold Chain Medicines**

* "Mesalazine, Amoxicillin and Empagliflozin move fastest."
* "The **three slowest of all 63 medicines are exactly the three cold-chain products**: the two insulins and
  Semaglutide. But their classes are among the top revenue earners. They are low-volume, high-value, and they stay
  longer in refrigerated storage, which is a risk we will monitor in Phase 2 and 3."
* Show the **Cold chain** filter → *Cold-chain (2-8 °C)*.

---

## 3. Live refresh 1 (R5) (2-3 minutes)

**Say:** "Now I add a new month of data. One command generates May 2026, about 14,000 sales and 756 hospital rows,
including about 1% deliberately bad rows."

```powershell
.\milestone2\scripts\demo_refresh.ps1 -Record
```

While it runs (about 4-5 minutes):

1. **Tab 5 (Airflow):** refresh the page; a new run `watcher__...` appears. "The file-watcher saw the new files and
   triggered the pipeline through the Airflow REST API." Open the *Graph* view and show the tasks turning green:
   ingest → validate → stream simulation (2 minutes of live events) → transform → DQ checks → summary tables →
   **publish_bi_layer**.
2. **Tab 6 (Batch ingestion):** "Each file is logged: rows loaded vs rejected. The rejected rows are exactly the
   bad rows we injected."
3. When the script prints the BEFORE / AFTER table, point at the lines marked `<- changed`.

**Then go to tab 1 (Overview)** and wait a few seconds (auto-refresh 10 s):

* *Refresh* label changes to **R5 (2026-05)**
* *Latest sale date* → **31 May 2026**
* *Fact rows* grows by **14,756**, and *Rows added by last refresh* turns green
* Net revenue goes up by about **$180,000**
* The *Refresh history* table gets a new row; the *Warehouse growth* line gets a new step.

---

## 4. Live refresh 2 (R6) (2-3 minutes)

Run the same command again:

```powershell
.\milestone2\scripts\demo_refresh.ps1 -Record
```

* Show tab 4 or tab 2 this time, so the teacher sees a second dashboard change (time axis now reaches June 2026).
* *Refresh* label → **R6 (2026-06)**, latest sale **30 Jun 2026**.
* "Each refresh adds data on top of the history; the warehouse is never emptied."

---

## 5. Idempotency + monitoring (1 minute)

Optional, if there is time (about 4 minutes):

```powershell
.\milestone2\scripts\demo_reingest.ps1
```

"This drops the files we just processed into the landing folder **again**. The pipeline runs, but adds **0 rows**:
every row is rejected as *duplicate PK already in staging*. Re-running never creates duplicates."

Quick tour of the monitoring folder (*Phase 1 – Pipeline Monitoring*): batch success rate 100%, events/second and
latency of the stream, storage growth, and query performance (summary tables are about 10x faster on the sales
queries).

---

## 6. If something goes wrong

| Problem | What to do |
|---|---|
| `docker` not found / not running | Start **Docker Desktop**, wait for *Engine running*, run `start_all.ps1` again. |
| A service is `unhealthy` or `starting` | Wait 1 minute (Airflow needs ~60 s after a restart). Then `docker compose ps`. If Airflow stays unhealthy: `docker compose restart airflow`. |
| The refresh script waits a long time | Normal: the stream simulation alone takes 2 minutes; a refresh takes 4-6 minutes. Keep talking about the Airflow graph. |
| Grafana shows old numbers | Click the refresh icon (top right) or press F5; check the time picker says *2023-01-01 to now*. |
| Grafana asks for a login | admin / admin (click *Skip* if it asks to change the password). |
| The refresh script fails | Open Airflow, click the red task → *Logs*. Run `demo_status.ps1` to show the current state, and use the evidence already recorded in `milestone2/docs/refresh_evidence.md` (R3 and R4). |
| Laptop is slow | Close Chrome tabs you don't need; Docker uses ~3-4 GB RAM. |

---

## 7. Likely questions and short answers

**Why DuckDB and Postgres, why not one database?**
Postgres is good at many small writes, constraints and concurrent users, so it holds staging, monitoring and the BI
serving tables. DuckDB is a columnar analytics engine; star-join queries over half a million rows run in
milliseconds, so it holds the star schema.

**Why a separate BI serving layer (`bi` schema)?**
DuckDB allows only one writer, and Airflow writes to it during every refresh. If Grafana read the DuckDB file
directly it could lock the pipeline or read half-written data. The task `publish_bi_layer` copies small, indexed,
BI-ready tables into Postgres and swaps them in one transaction, so Grafana always sees a complete version.

**What is SCD Type 2?**
Slowly Changing Dimension type 2 keeps history. When a medicine's price changes we do not overwrite it: the old row
gets `valid_to` and `is_current = false`, and a new row starts on the change date. Each refresh changes 3 prices, and
the mart now holds price history for several medicines (MED007 already has three versions). Sales join to the
version that was valid on the sale date.

**How does idempotency work?**
Three layers: (1) unique natural keys in staging, plus the validation rule "duplicate PK already in staging";
(2) a watermark on `stg_id`, so the transform reads only new staging rows; (3) the fact load skips keys that already
exist. Re-running or re-ingesting adds 0 rows; we demonstrated it.

**Why are the margins equal across channels?**
In this dataset unit prices and costs are defined per medicine, and every channel has the same promotion mix
(~84% of sales without promotion). Margin only differs by promotion: discount points come straight out of margin.

**What does the generator do?**
It samples recent real rows, moves them into the next month, continues the ID patterns, recalculates revenue,
discount, tax, COGS and margin consistently, changes 3 medicine prices (SCD2), and adds about 1% deliberately bad rows
(price ≤ 0, null or unknown MedicineID, invalid date, duplicate key) to prove validation works.

**How do you know the dashboards are correct?**
After every publish, an automatic check compares the totals in `bi` with the DuckDB facts (revenue, units, rows) and
fails the task on any difference. In addition, 68 automated tests pass, including one that runs every dashboard
panel query against the database.

**Why are the refresh months not seasonal?**
The generator uses the *average* month (14,000 sales). The real history has strong December/January peaks, which we
show in the trend chart; we document this as an assumption.

---

## 8. Recording the demo video

* **Windows Xbox Game Bar:** press `Win + Alt + R` to start and stop recording the active window (`Win + G` opens the
  bar and its settings). Videos are saved in `Videos\Captures`. It records one window at a time, so put the
  browser in front.
* **OBS Studio (free, records the whole screen):** add a *Display Capture* source and a microphone, then
  *Start Recording*. Set the output to 1080p, 30 fps, MP4.
* Tips: close notifications, zoom the browser to 90% so whole dashboards fit, rehearse once, and keep the video
  under 10 minutes. Upload it (YouTube *unlisted* or Google Drive with "anyone with the link") and put the link in
  the main README under *Demo video*.

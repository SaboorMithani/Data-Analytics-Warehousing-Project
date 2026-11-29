# Data insights: Phase 1 SDI mart

Exploratory analysis of the mart before designing the dashboards (updated 29 Nov 2026). Data as of **R4 (2026-04) re-run (no new data)**: latest sale 2026-04-30, latest demand month 2026-04-01, 556,000 sales and 30,240 hospital-demand records.

The queries are in `milestone2/src/data_insights.py`; the dashboard insight texts, the report and the slides use these figures.

## 1. Headline KPIs

| KPI | Value |
|---|---|
| Net revenue (after discounts) | $6,703,310.16 |
| Gross revenue | $6,778,629.24 |
| Gross margin | $1,567,919.85 |
| Gross margin % | 23.39% |
| Units (packs) | 664,584 |
| Transactions | 556,000 |
| Average order value | $12.06 |
| Hospital forecast (packs) | 6,289,571 |
| Hospital actual consumption (packs) | 6,362,856 |
| Forecast / actual | 0.9885 |
| Unfulfilled packs | 2,724 |
| Demand fill rate | 99.957% |
| Order fill rate (received / requested) | 92.69% |
| Forecast accuracy (100 - WAPE) | 93.88% |

## 2. Channels: revenue split and gross margin

| Channel | Transactions | Units | Net revenue | Share % | Gross margin | Margin % | Discount % | Avg order |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Retail | 339,015 | 405,116 | $4,038,191 | 60.24 | $944,622 | 23.392 | 1.109 | $11.91 |
| Hospital | 121,588 | 145,315 | $1,523,597 | 22.73 | $356,369 | 23.390 | 1.109 | $12.53 |
| E-commerce | 95,397 | 114,153 | $1,141,522 | 17.03 | $266,928 | 23.384 | 1.120 | $11.97 |

* **Retail dominates revenue (60.2%).** Hospital pharmacies bring 22.7% and E-commerce 17.0%.
* **Gross margin is the same in every channel** (Retail 23.39%, Hospital 23.39%, E-commerce 23.38%): the spread is 0.009 percentage points. Prices and unit costs are set per medicine, not per channel, so **the revenue mix, not channel profitability, is the differentiator**.
* Hospital pharmacies have the highest average order value ($12.53 vs $11.91 Retail).

## 3. Where gross margin really differs

### By promotion (the real margin driver)

| Promotion | Transactions | % of transactions | Discount % | Gross margin % |
|---|---:|---:|---:|---:|
| None | 467,509 | 84.08 | 0.00 | 24.24 |
| LOYALTY5 | 22,195 | 3.99 | 5.00 | 20.25 |
| SEASON5 | 22,284 | 4.01 | 5.00 | 20.25 |
| WELLNESS8 | 21,855 | 3.93 | 8.00 | 17.64 |
| ONLINE10 | 22,157 | 3.99 | 10.00 | 15.84 |

* Sales without a promotion earn **24.24%**; ONLINE10 sales earn only **15.84%**. Each point of discount comes straight out of margin.
* Promotion mix by channel (% of the channel's transactions):

| Channel | Promotion | % of channel transactions |
|---|---|---:|
| E-commerce | LOYALTY5 | 4.02 |
| E-commerce | None | 83.94 |
| E-commerce | ONLINE10 | 4.06 |
| E-commerce | SEASON5 | 3.96 |
| E-commerce | WELLNESS8 | 4.01 |
| Hospital | LOYALTY5 | 3.98 |
| Hospital | None | 84.13 |
| Hospital | ONLINE10 | 4.00 |
| Hospital | SEASON5 | 3.98 |
| Hospital | WELLNESS8 | 3.90 |
| Retail | LOYALTY5 | 3.99 |
| Retail | None | 84.11 |
| Retail | ONLINE10 | 3.96 |
| Retail | SEASON5 | 4.03 |
| Retail | WELLNESS8 | 3.92 |

### By therapeutic class, region and customer segment (small differences)

* Therapeutic classes range only **23.27%** (Biguanide) to **23.52%** (Analgesic and antipyretic).
* Regions: Northeast 23.392% ($2,933,358), South 23.377% ($1,400,024), West 23.397% ($1,306,327), Midwest 23.396% ($1,063,601).

* Customer segment x payer type: margin from **23.3%** (Adult chronic care / Hospital formulary) to **23.51%** (Adult acute care / Hospital formulary); the differences follow the discount share (1.24% vs 0.97%).

## 4. Trend and seasonality

| Year | Net revenue | Transactions |
|---|---:|---:|
| 2023 | $1,843,529 | 155,000 |
| 2024 | $1,962,998 | 165,000 |
| 2025 | $2,164,532 | 180,000 |
| 2026 | $732,251 | 56,000 |

Top 5 months: 2025-01 ($1,176,265), 2024-01 ($596,025), 2023-12 ($556,948), 2024-12 ($268,217), 2023-11 ($234,370).

* **December + January carry 46.4%** of 2023-2025 revenue: a strong winter peak (flu season / year-end stocking).
* Refresh months (generated): 2026-01: $182,343 (14,000 transactions), 2026-02: $182,166 (14,000 transactions), 2026-03: $181,956 (14,000 transactions), 2026-04: $185,787 (14,000 transactions).
* Same month one year earlier: 2026-01: $182,343 vs $1,176,265, 2026-02: $182,166 vs $83,023, 2026-03: $181,956 vs $86,883, 2026-04: $185,787 vs $77,479. The generator uses the *average* month (14,000 sales), so refresh months do not reproduce the seasonal peak. This is an assumption of the oversampling, not a business trend.

## 5. Hospitals: forecast vs actual and unfulfilled demand

| Hospital | Type | Region | Forecast | Actual | Forecast/actual | Unfulfilled | Demand fill % | Order fill % |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Desert Valley Hospital | Community Hospital | West | 311,971 | 317,070 | 0.9839 | 0 | 100.000 | 92.64 |
| Mercy Regional Hospital | General Hospital | Northeast | 455,697 | 462,465 | 0.9854 | 58 | 99.987 | 92.78 |
| Lakeside Community Hospital | Community Hospital | Midwest | 251,649 | 255,287 | 0.9857 | 0 | 100.000 | 92.65 |
| Southeast Regional Medical Center | General Hospital | South | 606,395 | 615,029 | 0.9860 | 22 | 99.996 | 92.50 |
| University Medical Center | Academic Medical Center | Northeast | 675,023 | 683,927 | 0.9870 | 452 | 99.934 | 92.70 |
| Coastal Care Hospital | Community Hospital | South | 266,111 | 269,574 | 0.9872 | 0 | 100.000 | 92.48 |
| Metro Specialty Institute | Specialty Hospital | Northeast | 296,910 | 300,413 | 0.9883 | 0 | 100.000 | 92.59 |
| New England Teaching Hospital | Academic Medical Center | Northeast | 602,658 | 609,577 | 0.9886 | 221 | 99.964 | 92.79 |
| Pacific University Hospital | Academic Medical Center | West | 924,283 | 934,600 | 0.9890 | 1,097 | 99.883 | 92.85 |
| Texas Central Hospital | General Hospital | South | 581,711 | 587,654 | 0.9899 | 142 | 99.976 | 92.79 |
| Great Lakes Medical Center | General Hospital | Midwest | 599,496 | 604,761 | 0.9913 | 136 | 99.978 | 92.74 |
| Gulf Coast Medical Center | Academic Medical Center | South | 717,667 | 722,499 | 0.9933 | 596 | 99.918 | 92.56 |

* **Every hospital under-forecasts slightly** (ratio 0.984 to 0.993): a small but systematic bias (the forecast is typically ~1% below actual consumption).
* Unfulfilled demand is rare: **103 of 30,240** hospital x medicine x month rows have any. 4 hospitals never ran short.
* Hospitals request **10.2%** more than they consume (order fill rate ~93% still covers demand), so buffers in the ordering process absorb most of the forecast error.

Unfulfilled by therapeutic class (top 8):

| Therapeutic class | Unfulfilled packs | Stock-out days |
|---|---:|---:|
| NSAID | 555 | 31 |
| Selective COX-2 inhibitor | 348 | 13 |
| Short-acting antimuscarinic | 242 | 15 |
| Opioid analgesic | 237 | 13 |
| Fluoroquinolone antibiotic | 202 | 14 |
| Atypical antipsychotic | 187 | 14 |
| Inhaled corticosteroid | 177 | 13 |
| Platelet aggregation inhibitor | 136 | 9 |

Top 10 hospital x medicine shortages:

| Hospital | Medicine | Class | Unfulfilled |
|---|---|---|---:|
| Pacific University Hospital | Celecoxib | Selective COX-2 inhibitor | 348 |
| Pacific University Hospital | Diclofenac Sodium | NSAID | 275 |
| Gulf Coast Medical Center | Tramadol | Opioid analgesic | 206 |
| Pacific University Hospital | Risperidone | Atypical antipsychotic | 187 |
| New England Teaching Hospital | Ipratropium Bromide | Short-acting antimuscarinic | 183 |
| Pacific University Hospital | Naproxen | NSAID | 170 |
| Gulf Coast Medical Center | Fluticasone Propionate | Inhaled corticosteroid | 153 |
| Great Lakes Medical Center | Clopidogrel | Platelet aggregation inhibitor | 136 |
| Gulf Coast Medical Center | Ibuprofen | NSAID | 110 |
| University Medical Center | Levofloxacin | Fluoroquinolone antibiotic | 102 |

Forecast quality per year:

| Year | Forecast/actual | Accuracy (100-WAPE) % | Unfulfilled |
|---|---:|---:|---:|
| 2023 | 0.9897 | 94.15 | 300 |
| 2024 | 0.9884 | 94.13 | 1,065 |
| 2025 | 0.9904 | 94.15 | 1,198 |
| 2026 | 0.9805 | 91.78 | 161 |

* 2026 rows come from the generator, which adds deliberate forecast noise (+/-10%), so their accuracy is lower. This is a property of the synthetic refresh data, not a business finding.

## 6. Medicines: fast vs slow movers

Velocity = packs per month over the period; category = tertiles of velocity over all 63 medicines.

| Category | Medicines | Slowest member (packs/month) | Fastest member (packs/month) |
|---|---|---:|---:|
| Fast | 21 | 292.2 | 449.1 |
| Medium | 21 | 219.0 | 289.5 |
| Slow | 21 | 113.3 | 218.3 |

Top 10 fast-moving (all time):

| Rank | Medicine | Class | Cold chain | Units | Packs/month | Revenue |
|---|---|---|---|---:|---:|---:|
| 1 | Mesalazine | Intestinal anti-inflammatory | N | 17,963 | 449.1 | $562,580 |
| 2 | Amoxicillin | Penicillin antibiotic | N | 17,821 | 445.5 | $104,761 |
| 3 | Empagliflozin | SGLT2 inhibitor | N | 16,980 | 424.5 | $306,050 |
| 4 | Duloxetine | SNRI antidepressant | N | 16,906 | 422.6 | $150,123 |
| 5 | Azithromycin | Macrolide antibiotic | N | 16,884 | 422.1 | $92,482 |
| 6 | Salbutamol | Short-acting beta-2 agonist | N | 16,370 | 409.2 | $181,588 |
| 7 | Omeprazole | Proton-pump inhibitor | N | 15,869 | 396.7 | $66,204 |
| 8 | Lactulose | Osmotic laxative | N | 15,606 | 390.2 | $138,617 |
| 9 | Celecoxib | Selective COX-2 inhibitor | N | 15,066 | 376.6 | $94,409 |
| 10 | Levofloxacin | Fluoroquinolone antibiotic | N | 15,036 | 375.9 | $127,541 |

Top 10 slow-moving (all time, slowest first):

| Rank (slow) | Medicine | Class | Cold chain | Units | Packs/month | Revenue |
|---|---|---|---|---:|---:|---:|
| 1 | Insulin Aspart | Rapid-acting insulin | Y | 4,532 | 113.3 | $220,768 |
| 2 | Semaglutide | GLP-1 receptor agonist | Y | 4,626 | 115.6 | $558,417 |
| 3 | Insulin Glargine | Long-acting insulin | Y | 5,704 | 142.6 | $285,833 |
| 4 | Amlodipine | Calcium-channel blocker | N | 5,890 | 147.2 | $18,460 |
| 5 | Diclofenac Sodium | NSAID | N | 6,021 | 150.5 | $20,710 |
| 6 | Acyclovir | Antiviral | N | 6,232 | 155.8 | $58,487 |
| 7 | Formoterol | Long-acting beta-2 agonist | N | 6,428 | 160.7 | $126,828 |
| 8 | Budesonide | Inhaled corticosteroid | N | 6,691 | 167.3 | $117,880 |
| 9 | Dapagliflozin | SGLT2 inhibitor | N | 7,021 | 175.5 | $121,020 |
| 10 | Risperidone | Atypical antipsychotic | N | 7,072 | 176.8 | $36,912 |

Cold-chain medicines (2-8 °C):

| Medicine | Class | Velocity rank (of 63) | Units | Revenue | Class revenue rank |
|---|---|---|---:|---:|---:|
| Insulin Glargine | Long-acting insulin | 61 | 5,704 | $285,833 | #7 |
| Semaglutide | GLP-1 receptor agonist | 62 | 4,626 | $558,417 | #2 |
| Insulin Aspart | Rapid-acting insulin | 63 | 4,532 | $220,768 | #9 |

* **The 3 slowest of all 63 medicines are exactly the 3 cold-chain products**, yet their classes rank #7, #2, #9 by revenue: low volume, high value. Slow refrigerated stock stays longer in 2-8 °C storage, so it is more exposed to temperature excursions and expiry. This links to Phase 2 (warehouse) and Phase 3 (IoT).

Within-class ranking (classes with more than one medicine, fastest first):

| Therapeutic class | Medicines | Ranking (units) |
|---|---|---|
| NSAID | 3 | Naproxen (10088), Ibuprofen (9212), Diclofenac Sodium (6021) |
| Proton-pump inhibitor | 3 | Omeprazole (15869), Esomeprazole (14589), Pantoprazole (11686) |
| SSRI antidepressant | 3 | Fluoxetine (12906), Sertraline (10212), Escitalopram (7738) |
| Angiotensin II antagonist | 2 | Losartan (10315), Valsartan (9043) |
| Antiepileptic | 2 | Levetiracetam (13055), Sodium Valproate (12489) |
| Atypical antipsychotic | 2 | Quetiapine (7821), Risperidone (7072) |
| Fluoroquinolone antibiotic | 2 | Levofloxacin (15036), Ciprofloxacin (9223) |
| Inhaled corticosteroid | 2 | Fluticasone Propionate (8667), Budesonide (6691) |
| Lipid-modifying agent | 2 | Rosuvastatin (8521), Atorvastatin (7260) |
| SGLT2 inhibitor | 2 | Empagliflozin (16980), Dapagliflozin (7021) |
| Sulfonylurea | 2 | Gliclazide MR (13702), Glimepiride (8776) |

## 7. Data notes

| Channel | Non-hospital sale (hospital_key = -1) | Sale through a hospital pharmacy |
|---|---:|---:|
| E-commerce | 95,397 |  |
| Hospital |  | 121,588 |
| Retail | 339,015 |  |

* `hospital_key = -1` in fact_sales is **not missing data**: it marks every Retail and E-commerce sale. The BI layer labels it *Non-hospital sale*.


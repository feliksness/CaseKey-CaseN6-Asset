# FINANCIAL_DATA.md — Financial and quantitative evidence base

> Tags: **[CASE]** · **[EXT]** verified external · **[EXT-SEC]** secondary external · **[CALC]** research-team calculation (formula shown) · **[ASSUMPTION]**.
> Rules applied: original currencies and units preserved; reporting period stated for every figure; market size never mixed with company revenue; calculations reproducible (Python script logic summarised in §9). Cut-off 19 Dec 2026.

---

## 0. Headline facts an analyst must know first

1. **MOL Austria's own P&L and balance sheet are not in the case** ("confidential"); the only company financials provided are **gross margin 5% (wholesale heating oil)**, **market share 10%**, **110 FTE / 125 headcount**, **20 trucks**, product-mix shares. [CASE]
2. MOL Austria **has filed annual accounts 2019–2025** with the Austrian commercial register (evi.gv.at); the PDFs exist but could **not be retrieved** in this research (automated access refused by the site). They are the single most valuable missing source → see §2 and DATA_GAPS G-10.
3. **The case's 2021–2024 heating-oil tonnages equal the official annual totals plus the December monthly figure counted a second time** — to within 0.6 t in every year. The 2025 figure (712,000 t) is a different-basis **industry estimate**. See §1.3. [CALC]/[EXT]
4. The **2026 oil-price shock** (from 28 Feb 2026) roughly lifted Austrian heating-oil retail prices from ~€1.05–1.10/L to a peak of €1.885/L (21 Sep 2026), and H1 2026 heating gas-oil deliveries fell **−27.6%** YoY. Not in the case. [EXT]

---

## 1. Market volume data (tonnes)

### 1.1 Case series [CASE]

| Year | Tonnes | YoY abs. [CALC] | YoY % [CALC] |
|---|---|---|---|
| 2021 | 1,021,448 | — | — |
| 2022 | 975,205 | −46,243 | −4.53% |
| 2023 | 881,511 | −93,694 | −9.61% |
| 2024 | 753,145 | −128,366 | **−14.56%** (case text says "−17%") |
| 2025 | 712,000 | −41,145 | −5.46% |

- CAGR 2021→2025 [CALC] = (712,000 / 1,021,448)^(1/4) − 1 = **−8.63% p.a.**; cumulative −30.30%.
- CAGR 2021→2024 [CALC] = (753,145 / 1,021,448)^(1/3) − 1 = −9.66% p.a.

### 1.2 Official series — "Gasöl für Heizzwecke" (heating gas-oil = Heizöl extra leicht), Federal Ministry consumption statistics (Erdöl-Verbrauchsstatistik, deliveries to market), tonnes [EXT]

| Year | Tonnes (Jan–Dec) | YoY % [CALC] | Source (December edition) |
|---|---|---|---|
| 2013 | 1,232,556 | — | [2014 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2014.pdf) |
| 2014 | 1,100,770 | −10.69% | same |
| 2017 | 1,176,575 | n/a | [2018 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2018.pdf) |
| 2018 | 1,066,005 | −9.40% | same |
| 2019 | 1,061,765 | −0.40% | [2019 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2019.pdf) |
| 2020 | 1,127,993 | +6.24% | [2020 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2020.pdf) |
| 2021 | 935,003 | −17.11% | [2021 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2021.pdf) |
| 2022 | 882,117 | −5.66% | [2022 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2022.pdf) |
| 2023 | 810,467 | −8.12% | [2023 ed.](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2023.pdf) |
| 2024 | 695,885 | **−14.14%** | [2025 Dec ed.](https://www.wko.at/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2025.pdf); [WIFO table 3.3.1](https://www.wifo.ac.at/wp-content/uploads/wtabellen/d/3.3.1_d_out.pdf) |
| 2025 | **719,202** | **+3.35%** | [2025 Dec ed.](https://www.wko.at/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2025.pdf) |

- CAGR 2021→2025 [CALC] = (719,202 / 935,003)^(1/4) − 1 = **−6.35% p.a.**; 2019→2025 = −6.29% p.a.
- These are **deliveries to the market**, not combustion; they include all users of heating gas-oil (households, services, public buildings), not only residential. [EXT]/[INTERPRETATION]
- 2024 quarterly (WIFO): Q1 143,027; Q2 158,357; Q3 198,603; Q4 195,899 t — showing that summer/autumn **fill-up buying** dominates deliveries. [EXT] [WIFO](https://www.wifo.ac.at/wp-content/uploads/wtabellen/d/3.3.1_d_out.pdf)

### 1.3 Reconciliation case vs official — the "December double-count" [CALC]/[EXT]

| Year | Case (t) | Official annual (t) | Difference (t) | Official **December** monthly value (t) | Difference − December |
|---|---|---|---|---|---|
| 2021 | 1,021,448 | 935,002.64 | 86,445.36 | 86,444.95 | 0.4 |
| 2022 | 975,205 | 882,117.39 | 93,087.61 | 93,087.78 | −0.2 |
| 2023 | 881,511 | 810,466.94 | 71,044.06 | 71,044.12 | −0.1 |
| 2024 | 753,145 | 695,885.06 | 57,259.94 | 57,260.01 | −0.1 |
| 2025 | 712,000 | 719,202.43 | −7,202.43 | 59,088.75 | n/a |

**Finding:** for 2021–2024 the case numbers = official full-year total + the December month again. The match is exact to the tonne in four consecutive years, which is very unlikely to be coincidence; the most plausible explanation is a spreadsheet error that summed the "December" and "January–December" columns of the December statistics. The 2025 case value instead equals the **FVMI industry estimate** published 31 Dec 2025 (712,000 t, "+2.3%") ([WKO/FVMI](https://www.wko.at/tirol/industrie/energierohstoff-kraftstoff/fvmi-dieselverbrauch-weiterhin-ruecklaeufig)), made when official data were available only to September 2025.

**Consequences:**
- Case 2021–2024 values are **inflated by 8–11%**; the 2025 value is **not inflated**. Mixing them makes 2024→2025 look like −5.5% when official data show **+3.35%**.
- The case's 4-year CAGR (−8.63%) is steeper than the official one (−6.35%).
- Any forecast using the case series must disclose this; a forecast using the official series must disclose the deviation from "data provided" (case constraint C-05).

### 1.4 Other published estimates (conflicting) [EXT]

| Publisher | Period | Figure | Stated change | Note |
|---|---|---|---|---|
| FVEK (industry association) | 2024 | ~631,000 t | −22.1% | Estimate when official data ran only to Sep 2024 ([WKO/FVEK](https://www.wko.at/industrie/energierohstoff-kraftstoff/2024-wurde-erneut-weniger-diesel-und-heizoel-verbraucht)); final official 2024 = 695,885 t |
| FVMI | 2025 | ~712,000 t | +2.3% | Estimate (data to Sep 2025); implies 2024 base ≈ 696,000 t [CALC: 712,000/1.023] — i.e., FVMI used the official 2024 figure, not 753,145 |
| Case | 2024 | 753,145 t | −17% | Does not reconcile with any source; chart implies −14.56% |

### 1.5 2026 year-to-date (official, latest available edition = June 2026) [EXT]

Source: [Verbrauchsstatistik 2026 (June ed.)](https://www.wko.at/oe/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2026.pdf); Feb and Mar editions via the same URL family ([Mar ed.](https://www.wko.at/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2026.pdf)).

| Period | 2026 (t) | 2025 (t) | Change |
|---|---|---|---|
| Jan–Feb | 134,865 | 102,548 | +31.5% [CALC] |
| March | 62,680 | 57,109 | +9.8% |
| Q1 (Jan–Mar) | 197,545 | 159,657 | +23.7% |
| Apr–Jun [CALC] | 75,302 | 217,386 | **−65.4%** |
| June | 30,310 | 70,228 | −56.8% |
| **H1 (Jan–Jun)** | **272,847** | **377,043** | **−27.6%** |

Interpretation guardrails: deliveries ≠ consumption; households likely **bought ahead** in Jan–Feb and **deferred** fill-ups after the March price spike (see §4). A full-year 2026 figure was **not yet published** at cut-off. [INTERPRETATION]

### 1.6 Reference market sizes (not MOL revenue) [CASE]/[EXT]

| Item | Period | Value | Source |
|---|---|---|---|
| Petrol + diesel consumption, Austria | 2024 | 7.23 Mt (diesel 5.56 Mt −4.5%; petrol 1.66 Mt +1.8%; ≈8.8bn L) | [CASE]; [EXT] [FVEK](https://www.wko.at/industrie/energierohstoff-kraftstoff/2024-wurde-erneut-weniger-diesel-und-heizoel-verbraucht) |
| Petrol + diesel consumption, Austria | 2025 (est.) | 7.1 Mt (diesel 5.41 Mt −5%; petrol 1.68 Mt +0.8%; ≈8.6bn L) | [EXT] [FVMI](https://www.wko.at/tirol/industrie/energierohstoff-kraftstoff/fvmi-dieselverbrauch-weiterhin-ruecklaeufig) |
| Heating oil as % of petrol + diesel | 2024 | 10.4% (case) / 9.6% (official) | [CALC] 753,145/7.23m; 695,885/7.23m |
| Heating gas-oil market value, retail, excl. VAT | 2025 | ≈ **€778m** | [CALC] 719,202 t ÷ 0.845 kg/L = 851m L × (€1.097/L ÷ 1.20) — [ASSUMPTION] density 0.845; average small-consumer price |

---

## 2. MOL Austria Handels GmbH — company financials

### 2.1 Provided in the case [CASE]

| Metric | Value | Period | Note |
|---|---|---|---|
| Gross margin, wholesale heating oil | 5% | not stated (assume 2025) | Basis (revenue incl./excl. taxes) not stated |
| Market share | 10% | not stated | Market undefined |
| Employees | 110 FTE / 125 headcount | not stated | "not representative" |
| Truck fleet | 20 | not stated | — |
| Product mix (share of total volume) | Diesel & other middle distillates ~60%; petrol ~25%; heating oil: blank | 2025 | — |
| Heating-oil EBITDA | "material… steadily declining… highly volume-driven" | — | qualitative only |
| Investment budget | €50m | 5-year transformation | — |
| ROI hurdle | ≥10–15% | — | definition not given |

### 2.2 Filed statutory accounts (exist, not retrieved) [EXT]
Listed on the official publication platform ([evi.gv.at FN 84355b](https://www.evi.gv.at/f/84355b)):

| Document | Balance-sheet date | File size | Register entry |
|---|---|---|---|
| Jahresabschluss (annual accounts) | 31 Dec 2025 | 300.9 KB | Jun 2026 |
| Konzernabschluss (group accounts) | 31 Dec 2025 | 2.2 MB | Jun 2026 |
| Jahresabschluss | 31 Dec 2024 | 2.8 MB | Jul 2025 |
| Konzernabschluss | 31 Dec 2024 | 8.0 MB | Jul 2025 |
| Jahresabschluss | 31 Dec 2023 | 4.1 MB | Jul 2024 |
| Jahresabschluss | 2022, 2021, 2020, 2019 | — | 2023, 2022, 2021 |

Direct document paths shown on the platform (for manual download): 2025 annual accounts `/urkunde/084355_0070732621341_000___000_30_38741360_PDF.pdf`; 2025 group accounts `/urkunde/084355_0070732621344_000___000_32_38741271_PDF.pdf`; 2024 annual `/urkunde/084355_0070732525943_000___000_30_35978021_PDF.pdf`; 2024 group `/urkunde/084355_0070732525913_000___000_32_35978380_PDF.pdf`; 2023 annual `/urkunde/084355_0070732423224_000___000_30_33001976_PDF.pdf` (all on `https://www.evi.gv.at`).
→ **Action:** download manually and extract revenue, gross profit, personnel costs, depreciation, fixed assets (depots, trucks), equity, liabilities. These would replace several assumptions below. Note that the "Konzernabschluss" filings may be the parent's consolidated accounts filed for exemption purposes; check before use. [INTERPRETATION]

### 2.3 Illustrative 2025 heating-oil baseline for MOL Austria [CALC — not case data]

Assumptions: [ASSUMPTION] A-03 MOL volume = 10% × market; A-05 density 0.845 kg/L (HEL typically ~0.82–0.86); A-04 price = BMWET average small-consumer price (2,000+ L) 2025 = €1.097/L incl. 20% VAT → €0.914/L excl. VAT; A-06 gross margin 5% on that revenue.

| Step | Formula | Case base (712,000 t) | Official base (719,202 t) |
|---|---|---|---|
| MOL volume (t) | 10% × market | 71,200 t | 71,920 t |
| MOL volume (L) | t × 1,000 ÷ 0.845 | 84.3m L | 85.1m L |
| Revenue excl. VAT | L × €0.914 | **≈ €77.0m** | ≈ €77.8m |
| Gross profit at 5% | revenue × 5% | **≈ €3.85m** | ≈ €3.89m |

Sensitivities [CALC]:
- Density 0.84 / 0.86 → 84.8m L / 82.8m L (±1%).
- Price at **2026 YTD average** (€1.536/L incl. VAT → €1.280 excl.): revenue ≈ €107.9m; GP at 5% ≈ €5.4m (if volume unchanged — but 2026 volume fell).
- ⚠️ A retail price includes the dealer's own margin and delivery cost; if MOL's "wholesale" 5% margin refers to a lower wholesale price, revenue would be lower. The case does not specify. Use as an order-of-magnitude anchor only.

### 2.4 What "replace lost revenue" means at this scale [CALC]
- Every **1% fall** in MOL heating-oil volume at 2025 prices ≈ **€0.77m revenue** and **€0.04m gross profit** (5%).
- A 30% volume decline (≈ the case's 2021–2025 cumulative fall) ≈ €23m revenue, ≈ €1.2m gross profit. (Arithmetic illustration of scale, not a forecast.)
- ROI hurdle on €50m: **€5.0–7.5m per year** if read as annual ROI (see REQUIREMENTS §5.1) — i.e., larger than the entire estimated 2025 heating-oil gross profit (~€3.9m).

---

## 3. MOL Group (parent) financials [EXT]

Reporting currency: MOL reports in **HUF** with USD translations; "Clean CCS EBITDA" is MOL's headline metric (current-cost-of-supply, excluding special items).

### 3.1 Full-year

| Metric | FY2024 | FY2025 | Change | Source |
|---|---|---|---|---|
| Group Clean CCS EBITDA | USD 3,073m | **USD 3,369m** (HUF 1,185.8bn) | +9.6% USD [CALC]; +6% HUF (reported) | [Strefa Inwestorów](https://strefainwestorow.pl/wiadomosci/20260220/mol-mial-w-2025-r-3369-mld-usd-oczyszczonej-ebitda-na-26-prognozuje-ok-3-mld-0); [MOL AGM release](https://www.kurzy.cz/tema/9966510.html) |
| Downstream Clean CCS EBITDA | USD 1,267m | USD 1,453m (HUF 508.4bn) | +14.7% USD; +10% HUF | same |
| Upstream EBITDA | USD 1,099m | USD 1,124m | +2.3% | Strefa |
| Consumer Services EBITDA | USD 743m | USD 927m (HUF 324.2bn) | +24.8% USD [CALC]; +20% HUF | Strefa; [Știri pe surse](https://www.stiripesurse.ro/grupul-mol-va-acorda-actionarilor-dividende-de-241-miliarde-de-forinti-afernte-anului-2025_3877517) |
| Profit before tax | — | ~USD 1.3bn | −11% | [The Diplomat](https://www.thediplomat.ro/2026/02/20/mol-group-reports-profit-before-tax-of-1-3-billion-usd-down-11-percent-in-2025/) |
| Net income | — | USD 810m | lower YoY (impairments) | [Quartr Q4 2025](https://quartr.com/events/mol-magyar-olaj-s-g-zipari-nyilv-nosan-muk-do-r-szv-nyt-rsas-g-mol-q4-2025_FVQem0zQ) |
| Revenue | — | USD 24.7bn | — | [EXT-SEC] [Wikipedia](https://en.wikipedia.org/wiki/MOL_(company)) |
| Operating cash flow | — | USD 2.8bn (USD 2.6bn before working capital) | — | Quartr |
| Capex | — | ~USD 1.5bn (guidance) | — | [Quartr Q3 2025](https://quartr.com/events/mol-magyar-olaj-s-g-zipari-nyilv-nosan-muk-do-r-szv-nyt-rsas-g-mol-q3-2025_FVQemuHy) |
| Net debt / EBITDA | — | 0.47x | — | [EXT-SEC] Quartr event list |
| Dividend (paid 2026 for FY2025) | — | HUF 241bn (~USD 782m) | — | [MOL AGM release](https://www.kurzy.cz/tema/9966510.html); [Economica](https://www.economica.net/mol-va-acorda-dividende-in-valoare-de-782-de-milioane-dolari-pentru-anul-2025_931785.html/amp) |
| Total equity | — | USD 12.9bn | — | [EXT-SEC] Wikipedia |
| Implied avg FX 2025 | — | ≈ 352 HUF/USD | — | [CALC] 1,185.8bn ÷ 3,369m |

### 3.2 2026 interim

| Period | Metric | Value | Source |
|---|---|---|---|
| Q1 2026 | Clean CCS EBITDA | USD 626m (−25% YoY); Downstream USD 69m (crude supply issues, constrained processing, price controls) | [MOL Q1 2026 release](https://www.bet.hu/newkibdata/129458713/MOL_2026Q1_results_20260508_eng.pdf) |
| Q2 2026 | Clean CCS EBITDA | USD 1,297m (Q2 2025: 685m) | [MOL H1 2026 report](https://bet.hu/newkibdata/129513190/Mol_Group_2026H1_Report_ENG.pdf) |
| H1 2026 | Clean CCS EBITDA | USD 1,923m vs 1,517m (+27% USD; +8% in HUF: 606.8bn vs 563.9bn) | same |
| H1 2026 | Profit from operations | USD 1,258m vs 681m | same |
| Q3 2026 | Profit before tax | USD 1,250m, incl. USD 233m one-offs; realised hydrocarbon price ~USD 98/boe | [chemXplore](https://chemxplore.com/news/mol-group-q3-2026-results); [MOL release via kurzy.cz](https://www.kurzy.cz/tema/10277365.html) |
| Guidance 2026 (set Feb 2026) | Guidance | Clean CCS EBITDA ~USD 3bn; PBT ~USD 1.5bn; ND/EBITDA < 1.0x | [Quartr](https://quartr.com/events/mol-magyar-olaj-s-g-zipari-nyilv-nosan-muk-do-r-szv-nyt-rsas-g-mol-q4-2025_FVQem0zQ); [kurzy.cz](https://www.kurzy.cz/tema/9946578.html) |

Relevance: the €50m budget is **~1.6% of MOL's 2025 Clean CCS EBITDA** [CALC: €50m vs USD 3,369m at ~1.08 USD/EUR ≈ €3.1bn — FX [ASSUMPTION]] and small relative to the USD 4bn+ green-investment plan → affordability at group level is not the binding constraint; the ROI hurdle is.

### 3.3 Strategic financial targets [EXT]
- Low-carbon capex 30–40% of 2025–2030 capex ([MOL, Mar 2024](https://www.bet.hu/newkibdata/129030410/MOL_Strategy%20update_ENG_20240313.pdf)).
- Consumer Services EBITDA ~USD 1bn by 2030 ([BBJ](https://BBJ.HU/economy/energy/energy-trade/mol-to-boost-share-of-low-carbon-capex)); 2025 actual USD 927m.

---

## 4. Price data — heating oil extra light (HEL), Austria [EXT]

### 4.1 Weekly small-consumer price (2,000–5,000 L, EUR/L, incl. taxes)
Sources: [BMWET 2025](https://www.bmwet.gv.at/Themen/Energie/kosten/2025.html); [WKO/FVEK consumer prices 2026](https://www.wko.at/oe/industrie/energierohstoff-kraftstoff/kraftstoff-heizoel-verbraucherpreise-2026.pdf) (column "HEL/KV"); [2024](https://wko.at/ktn/industrie/mineraloelindustrie/kraftstoff-heizoel-verbraucherpreise-2024.pdf).

| Statistic | Value (EUR/L) |
|---|---|
| 30 Dec 2024 | 1.129 |
| 2025 simple average of 52 weekly values [CALC] | **1.097** (min 1.013 on 12 May; max 1.200 on 20 Jan) |
| 29 Dec 2025 | 1.058 |
| 23 Feb 2026 (pre-war) | 1.099 |
| 9 Mar 2026 | 1.625 |
| 6 Apr 2026 | 1.836 |
| 29 Jun 2026 (trough) | 1.271 |
| 21 Sep 2026 (peak) | **1.885** |
| 7 Dec 2026 (latest) | 1.611 |
| 2026 YTD average (49 weeks to 7 Dec) [CALC] | **1.536** (+40% vs 2025 avg) |

- [EXT] Austrian Energy Agency price index: HEL **+70.0% YoY in October 2026** and +3.0% MoM; not covered by the fuel-price brake ([news.at/APA](https://www.news.at/wirtschaft/haushaltsenergie-auch-im-oktober-auf-rekordhoch)); +60%+ YoY in September 2026 ([ORF](https://orf.at/stories/3444551/)).

### 4.2 Tax and levy components (per 1,000 L HEL) [EXT]/[CALC]

| Component | Value | Source / formula |
|---|---|---|
| Mineral-oil tax, marked gas-oil ≤10 mg/kg S | **€98 / 1,000 L** (€128 otherwise) | [MinStG §3](https://www.jusline.at/gesetz/MinStG/paragraf/3.pdf) |
| Mineral-oil tax, diesel with ≥66 L bio per 1,000 L | €397 / 1,000 L (€425 otherwise) | same — heating-oil tax advantage ≈ €299/1,000 L [CALC] |
| CO₂ price (NEHG) | €55/t CO₂ (2025–2027) | [BMF](https://www.bmf.gv.at/themen/klimapolitik/carbon-markets/nationales-emissionszertifikatehandelsgesetz-2022-NEHG-2022/entwicklung-und-handelsphasen.html) |
| CO₂ cost per litre (net) | ≈ €0.146/L | [CALC] ≈2.65 kg CO₂/L gas-oil [ASSUMPTION, standard factor] × €55/t |
| CO₂ cost per litre (incl. VAT) | ≈ €0.17/L | [CALC] cross-check: FVEK reported 14.2 ct/L for diesel at €45/t → ×55/45 = 17.4 ct/L |
| VAT | 20% | Austrian standard rate [ASSUMPTION — general knowledge] |

### 4.3 "Heizöl Leicht" maximum ex-refinery consumer price (EUR/t, excl. VAT) [EXT]
⚠️ This refers to **Heizöl Leicht (ÖNORM C 1108)**, a different product used mainly in larger installations — **not** residential HEL. Range 2026: €849.94/t (9 Jan) to €1,709.94/t (28 Oct); 15 Dec 2026 €1,379.94/t; includes a trade margin of €18.90/t, mineral-oil tax €60.00/t and CO₂ cost €181.04/t ([WKO/FVEK](https://www.wko.at/oe/industrie/energierohstoff-kraftstoff/kraftstoff-heizoel-verbraucherpreise-2026.pdf)). Do **not** use for B2C revenue.

---

## 5. Household / demand-side metrics [EXT]

| Metric | Value | Period | Source |
|---|---|---|---|
| Households with oil as main heating | **443,000** (down ~74,000 vs 2021/22 → ≈517,000 [CALC]) | winter 2023/24 | Statistik Austria via [topagrar](https://www.topagrar.com/energie/news/holz-ist-klare-nummer-eins-bei-osterreichs-haushalten-20014562.html), [Geldmarie](https://www.geldmarie.at/ad-hoc/25074918-heizsysteme-heizungen-in-oesterreich-2025.html) |
| Oil households ~20 years earlier | ~911,000 (oil boilers) / ~934,000 (2006) | 2003/04–2006 | same (two secondary figures) |
| Oil share of household space-heating energy | ~16% (≈ equal to gas) | 2023/24 | topagrar |
| Household space-heating energy total | 207,473 TJ | 2023/24 | [Statistik Austria](https://www.statistik.at/statistiken/energie-und-umwelt/energie/energieeinsatz-der-haushalte) |
| New oil boilers installed | ~1,000 per year | recent | topagrar |
| Oil heating systems in residential buildings (gov. estimate) | ~530,000 + ~100,000 in service buildings | 2022 | [Gov. bill RV 1773](https://www.parlament.gv.at/dokument/XXVII/I/1773/fname_1479041.pdf) |
| Industry claim: households with liquid-fuel heating | ~600,000 (1.2m people) | 2023 | [EWO](https://www.wko.at/stmk/handel/energiehandel/ewo-infoblatt-oelheizungshaushalte-4-2023-fin.pdf) — industry body, higher than Statistik Austria |
| Average deliveries per oil household | ≈1.6 t ≈ 1,900 L/yr | 2025 vs 2023/24 households | [CALC] 712,000 / 443,000 — overstated because market includes non-residential |

---

## 6. Subsidy and policy money flows [EXT]

| Item | Value | Source |
|---|---|---|
| Sanierungsoffensive 2026 total budget | €360m (fully committed; Kesseltausch registrations closed 10 Jul 2026) | [BMLUK](https://www.bmluk.gv.at/service/presse/klima-umwelt/2026/sanierungsoffensive-2026-alle-foerdermittel-abgeholt.html); [BMLUK](https://www.bmluk.gv.at/themen/klima-und-umwelt/klima/klima-initiativen-und-foerderungen/ufg/sanierung_kesselaustausch.html) |
| 2027 budget | €360m: **€179m Kesseltausch**, €181m thermal renovation | [BMLUK](https://www.bmluk.gv.at/themen/klima-und-umwelt/klima/klima-initiativen-und-foerderungen/ufg/sanierung-kesselaustausch-2027.html) |
| Kesseltausch max. per single-family house (from 2 Nov 2026, also 2027) | €6,000 wood; €5,000 heat pump; €4,000 district heating; max 30% of eligible cost | [WKO Installateure](https://www.wko.at/wirinstallateure/sanierungsoffensive); [BMLUK](https://www.bmluk.gv.at/service/presse/klima-umwelt/2026/kesseltausch-startet-neu-foerderung.html) |
| Earlier 2026 levels (for comparison) | district heating €6,500; wood central heating €8,500 (max 30%) | [umweltfoerderung.at](https://www.umweltfoerderung.at/fileadmin/user_upload/umweltfoerderung/Webinar_Sanierungsbonus/Webinar_Sanierungsoffensive_2026_Kesseltausch.pdf) |
| Q1 2026 uptake | 31,600 households switched; ~15,600 Kesseltausch registrations/applications | [BMLUK](https://www.bmluk.gv.at/service/presse/klima-umwelt/2026/totschnig-sanierungsoffensive-wirkt--31600-haushalte-steigen-im-ersten-quartal-auf-erneuerbare-waerme-um.html) |
| EU Social Climate Fund for Austria | up to €579m (2026–2032) | Parliamentary debate ([Parlament](https://www.parlament.gv.at/dokument/XXVIII/NRSITZ/85/A_-_19_05_15_00988255.pdf)) — secondary, political speech |

---

## 7. Benchmarks for alternative businesses (market-level, Austria) [EXT]

| Market | Metric | Value | Period | Source |
|---|---|---|---|---|
| Heating heat pumps | Domestic sales | 45,872 units (+5.6%) | 2024 | [Marktstatistik 2024](https://nachhaltigwirtschaften.at/resources/nw_pdf/schriftenreihe-2025-23b_marktstatistik-2024-kurzfassung.pdf) |
| Heat pumps (all) | Turnover / jobs | €1,717m / 2,944 FTE | 2024 | same |
| Heat pumps (Branchenradar method) | Units | ~29,200 (−18%); revenue ~€255m (−17%) | 2026 forecast | [Tiroler Tageszeitung](https://www.tt.com/artikel/30948670/energiewende-auf-der-bremse-waermepumpen-und-photovoltaik-verlieren-an-schwung) |
| Biomass boilers | Units | 31,167 (+96%); pellets 20,887 (+160.5%) | 2024 | Marktstatistik 2024 |
| Boilers & stoves | Turnover | €1,750m | 2024 | same |
| PV | New capacity / turnover | 2,509 MWp (−3.6%) / €3,891m | 2024 | same |
| PV (Branchenradar) | New capacity | ~1,090 MWp (≈ −⅓) | 2026 forecast | TT |
| Solar thermal | New capacity / turnover | 33.3 MWth / ~€92–95m | 2024 | same |

⚠️ Methodologies differ (ENFOS/BMIMI vs Branchenradar); do not splice series.

---

## 8. Summary of key ratios [CALC]

| Ratio | Value | Formula |
|---|---|---|
| Case CAGR 2021–25 | −8.63% | (712,000/1,021,448)^(1/4)−1 |
| Official CAGR 2021–25 | −6.35% | (719,202/935,003)^(1/4)−1 |
| Official CAGR 2019–25 | −6.29% | (719,202/1,061,765)^(1/6)−1 |
| H1 2026 YoY deliveries | −27.6% | 272,847/377,043−1 |
| HEL price 2026 YTD vs 2025 avg | +40% | 1.536/1.097−1 |
| ROI hurdle (annual reading) | €5.0–7.5m/yr | 10–15% × €50m |
| Est. 2025 MOL HO gross profit vs ROI hurdle | 0.5–0.8× | €3.85m / €7.5m … €5.0m |

## 9. Calculation notes
All [CALC] figures were computed in Python from the tabulated inputs above (no rounding until display). Key constants: density 0.845 kg/L; VAT 20%; CO₂ factor 2.65 kg/L. Weekly price averages are unweighted simple means of published weekly values (not volume-weighted), which slightly misstates the effective annual price because deliveries are seasonal.

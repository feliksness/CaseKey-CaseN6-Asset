# DATA_GAPS_AND_ASSUMPTIONS.md — Gaps, conflicts, unverifiable claims, assumptions, open questions

> Tags: **[CASE]** · **[EXT]** · **[CALC]** · **[ASSUMPTION]** · **[INTERPRETATION]**. Severity: **High** = could change the forecast or the investment conclusion; **Medium** = affects precision; **Low** = cosmetic/contextual. Cut-off 19 Dec 2026.

---

## 1. Conflicting figures and data-quality problems

| ID | Issue | Evidence | Severity | Recommended handling |
|---|---|---|---|---|
| **G-01** | **Case 2021–2024 tonnages = official totals + December counted twice** | Differences vs official annual totals equal the official December values within ±0.4 t in all four years (2021: 86,445 vs Dec 86,445; 2022: 93,088 vs 93,088; 2023: 71,044 vs 71,044; 2024: 57,260 vs 57,260) — `FINANCIAL_DATA.md` §1.3; sources: [2021](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2021.pdf), [2022](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2022.pdf), [2023](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2023.pdf), [2024/25](https://www.wko.at/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2025.pdf) | **High** | Present both series; prefer the official series for trend estimation and disclose the reconciliation; or use case data "as provided" with an explicit caveat. Either way, never compute 2024→2025 change across the two bases. |
| **G-02** | **Case 2025 value (712,000 t) is an industry estimate, on a different basis from 2021–2024** | Equals FVMI estimate of 31 Dec 2025 (data to Sep 2025) ([WKO/FVMI](https://www.wko.at/tirol/industrie/energierohstoff-kraftstoff/fvmi-dieselverbrauch-weiterhin-ruecklaeufig)); final official 2025 = 719,202 t (+3.35%) | **High** | Use 719,202 t as the official 2025 base; note case value differs by −1.0%. |
| **G-03** | **"−17%" in 2024 does not reconcile** | Case chart: −14.56%; official: −14.14%; FVEK estimate: −22.1% (to 631,000 t) | Medium | Cite the computed figure; flag the text as inconsistent. |
| **G-04** | **"Residential" market vs data covering all heating gas-oil users** | Case asks for a *residential* forecast; the statistics cover deliveries of heating gas-oil to all users (households, services, public). Government estimate: ~530,000 oil systems in residential vs ~100,000 in service buildings (2022) ([RV 1773](https://www.parlament.gv.at/dokument/XXVII/I/1773/fname_1479041.pdf)) | **High** | Define the forecast base explicitly; if splitting residential, state the share assumption (no official split found). |
| **G-05** | **Deliveries ≠ consumption** | Tank-filling behaviour shifts volumes between years (e.g., Jan–Feb 2026 +31.5%, Apr–Jun 2026 −65%) | Medium | Smooth or use multi-year averages; treat 2026 as a distorted base year. |
| G-06 | Statistik Austria household survey vs deliveries | 16% of 207,473 TJ ≈ 33,200 TJ ≈ ~780 kt heating-oil-equivalent [CALC at 42.6 GJ/t, ASSUMPTION], which exceeds total 2024 deliveries (696 kt) | Low–Medium | Survey shares are rounded and survey-based; do not use them to size volumes. |
| G-07 | Number of oil-heated households | Statistik Austria (via press): 443,000 (2023/24); gov. 2022: ~530,000 residential systems incl. single stoves; industry (EWO): ~600,000 households | Medium | Use Statistik Austria 443,000 as base; note definitions (main heating system, main residences only). |
| G-08 | MOL Group facts | Case: >2,000 stations, >25,000 staff; Wikipedia: ~2,400 stations, 28,743 (also 28,473) staff (2025); refineries: "four" (Wikipedia) vs "three" (2026 press) | Low | Use case lower bounds or cite current figures with source. |
| G-09 | MOL Austria headcount | Case 110 FTE/125 heads ("not representative"); employer profile: 51–100 employees ([karriere.at](https://www.karriere.at/jobs/7832990)) | Low | Use case figures for the case; note discrepancy. |
| G-10 | MOL Austria managing director | Firmenbuch: Hußler & Novak; FVEK report lists Günther Schröttner as GF ([Branchenreport 2024](https://www.wko.at/oe/industrie/mineraloelindustrie/branchenreport-mineraloelindustrie-2024.pdf)) | Low | Use register data. |
| G-11 | 2005 "Roth" acquisition | Wikipedia says MOL acquired the "Roth filling station chain" in 2005; not independently confirmed; Roth Energie still operates independently | Low | Treat as unverified. |
| G-12 | Depot/office locations | Case: depots Korneuburg & Graz; offices Vienna, Graz, Trofaiach. Industry list shows tank storage >1,000 m³ in Trofaiach (operator unnamed) ([WKO](https://www.wko.at/industrie/energierohstoff-kraftstoff/basis-presseinformationen)) | Low | Use case; note possible additional storage. |
| G-13 | Phase-out framing | Case speaks of a government push to phase out oil heating; final EWG (2024) has no obligation for existing buildings; 2035 phase-out was only in the 2022 draft ([WKO](https://www.wko.at/ktn/industrie/erneuerbare-waerme-gesetz-im-nationalrat-beschlossen); [Parliament](https://www.parlament.gv.at/gegenstand/XXVII/ME/212)) | **High** for forecast assumptions | Model decline as economics/subsidy/new-build driven, with scenario for possible future mandates. |
| G-14 | Weather normalisation | No heating-degree-day data collected; 2025 described as colder by a secondary source | Medium | Obtain HDD data (e.g., ZAMG/GeoSphere) if weather-adjusting. |

## 2. Missing information (not in case, not found externally)

| ID | Missing item | Why it matters | Where it might be found |
|---|---|---|---|
| M-01 | **MOL Austria P&L, balance sheet, cash flow** (revenue, COGS, gross profit, opex, EBITDA, D&A, assets, debt) | Revenue/margin baseline; fixed-cost structure; stranded-asset exposure | Filed accounts 2019–2025 on [evi.gv.at](https://www.evi.gv.at/f/84355b) (automated retrieval refused; manual download possible) |
| M-02 | **Heating-oil share of MOL Austria volume (2025)** — blank in case | Converts market share to volume, cross-check with 10% share | Ask organisers; filed accounts (may not split) |
| M-03 | Definition of **market share 10%** (heating oil? all products? B2C?) | Volume baseline | Ask organisers |
| M-04 | Basis of **5% gross margin** (wholesale vs B2C; on revenue incl./excl. excise and CO₂; period) | Gross-profit baseline | Ask organisers |
| M-05 | **Price** at which MOL sells heating oil | Revenue baseline | Not in case; proxy: BMWET small-consumer price |
| M-06 | Number of B2C customers, average order size, churn | Retention economics | Not available |
| M-07 | Fixed vs variable cost split; depot capacities; truck age/specs | Operating leverage; asset redeployment | Filed accounts (partly); not public |
| M-08 | **ROI definition** and horizon; **WACC/hurdle**; tax rate | Investment test | Ask organisers; Austrian corporate tax 23% [ASSUMPTION — general knowledge, verify] |
| M-09 | Whether the €50m may include opex, working capital, M&A | Feasibility of options | Ask organisers |
| M-10 | Timing of the €50m (upfront vs staged) | IRR/ROI | Ask organisers |
| M-11 | Customer geography (which states) | Regulatory exposure; subsidy demand | Not available; depots suggest Lower Austria/Vienna and Styria |
| M-12 | MOL brand awareness/trust in Austria | Brand-leverage requirement | Not available; MOL left Austrian retail in 2015 |
| M-13 | Competitor market shares | Competitive dynamics | Not public |
| M-14 | Full-year 2026 deliveries | Base year | Publication expected early 2027 |
| M-15 | Household heating survey 2025/26 | Updated stock of oil households | Statistik Austria, likely 2027 |

## 3. Unverifiable or weakly supported claims

| Claim | Source | Status |
|---|---|---|
| Heating oil is "margin-attractive" for MOL Austria | [CASE] | Not verifiable; conflicts with 5% gross margin unless 5% is high relative to other products (unknown) |
| Heating-oil EBITDA "material" | [CASE] | No number given |
| "Some states target significantly earlier bans on new oil boiler installations" | [CASE] | Historically true (NÖ 2019 vs federal 2020); now superseded by federal EWG for new buildings; existing-building rules vary (partly verified) |
| Industry claims: 600,000 oil households; 40% savings from boiler modernisation | EWO/WKO Energiehandel | Advocacy sources; higher than official |
| ETS2 prices of €250–340/t | Parliamentary speech | Political claim |

## 4. Assumptions used in this database (explicit)

| ID | Assumption | Value | Used in | Sensitivity |
|---|---|---|---|---|
| A-01 | ROI definition | Annual ROI = annual profit ÷ €50m (alternative readings shown) | REQUIREMENTS §5.1, FINANCIAL §2.4 | High |
| A-02 | Base year and base volume | 2025; 719,202 t official (712,000 t case) | FINANCIAL §2.3 | ±1% |
| A-03 | MOL heating-oil volume | 10% × national heating gas-oil deliveries | FINANCIAL §2.3 | High (if share is of something else) |
| A-04 | Price for revenue | €1.097/L incl. VAT (2025 avg small-consumer price) → €0.914 excl. VAT | FINANCIAL §2.3 | High (wholesale vs retail) |
| A-05 | Density | 0.845 kg/L (range 0.82–0.86) | conversions | ±2% |
| A-06 | Gross margin applies to that revenue | 5% | FINANCIAL §2.3 | High |
| A-07 | VAT | 20% | price conversions | Low |
| A-08 | CO₂ emission factor gas-oil | ~2.65 kg CO₂/L | CO₂ cost per litre | Low |
| A-09 | EUR/USD | ~1.08 for order-of-magnitude group comparison | FINANCIAL §3.2 | Low |
| A-10 | Weekly price averages unweighted | simple mean | FINANCIAL §4 | Low–Medium (seasonal deliveries) |

## 5. Questions requiring further investigation / clarification from organisers

1. Is the **10% market share** measured on Austrian heating-oil volume? On B2C only?
2. What is the **heating-oil share of total volume (2025)** (blank cell)?
3. Is the **5% gross margin** on B2C delivered sales or wholesale? Gross of excise/CO₂?
4. How is **ROI** defined (annual, cumulative over 5 years, IRR)? Pre- or post-tax? On EBITDA or EBIT?
5. Can the €50m be used for **acquisitions** (e.g., an installer), or only organic capex?
6. Should the forecast use the **case series as given** or may teams correct it with official data?
7. Should the forecast reflect **2026 events** (oil shock, H1 2026 volume collapse)?
8. Should "residential" be separated from total heating gas-oil deliveries?
9. Are there constraints on **headcount** changes or redeployment of drivers/depot staff?
10. Is a **B2B** element allowed as part of a B2C-led portfolio?

## 6. Contradictions between the case and external sources (summary)

| # | Case says | External evidence | Source |
|---|---|---|---|
| 1 | 2024: 753,145 t | 695,885 t (official) | Verbrauchsstatistik |
| 2 | 2024 change −17% | −14.1% official; −22.1% FVEK estimate | as above; FVEK |
| 3 | 2021–2023: 1,021,448 / 975,205 / 881,511 t | 935,003 / 882,117 / 810,467 t | Verbrauchsstatistik |
| 4 | 2025: 712,000 t (implies −5.5% vs 2024 in case) | 719,202 t, +3.35% official | Verbrauchsstatistik |
| 5 | Government "aggressively pushing" phase-out of oil heating | No federal replacement mandate for existing buildings; subsidies cut/stop-go 2025–2026 | WKO; TT; BMLUK |
| 6 | MOL Group >25,000 staff, >2,000 stations | 28,743 staff; ~2,400 stations (2025) | Wikipedia |
| 7 | CO₂ price €55/t "rising" | Fixed at €55/t through 2027; ETS2 from 2028 | BMF |

# REQUIREMENTS_AND_CONSTRAINTS.md — MOL Austria Transition Strategy

> Every explicit and implicit constraint extracted from the case, plus externally verified constraints that a solution must respect. Tags: **[CASE]**, **[EXT]**, **[CALC]**, **[ASSUMPTION]**, **[INTERPRETATION]**. Research cut-off 19 Dec 2026.
> Each constraint has an ID (C-xx) so that later work can reference it.

---

## 1. Explicit constraints from the case

| ID | Constraint | Exact case basis | Type |
|---|---|---|---|
| C-01 | **Investment budget: EUR 50 million** "allocated for this transformation" | p.4 | Budget (hard cap) |
| C-02 | **Minimum 10–15% ROI** on the proposed investment | p.4 | Financial hurdle |
| C-03 | **Forecast horizon 2026–2030** (5 years) | p.4 task 1 | Time |
| C-04 | Forecast scope: **Austrian residential heating-oil market** | p.4 task 1 | Scope |
| C-05 | Forecast must be **based on the consumption statistics, legislative trends and sustainability targets provided** | p.4 task 1 | Method/evidence |
| C-06 | Forecast must show **expected decline** AND **impact on MOL Austria revenue and gross margin** from heating oil | p.4 task 1 | Output content |
| C-07 | Propose an **alternative B2C** product or service | p.4 task 2 | Segment (B2C only) |
| C-08 | New portfolio must **replace the projected loss of heating-oil revenue over the next five years** | p.4 task 2 | Revenue-replacement target |
| C-09 | Recommendation must be **grounded in the 5-year forecast** and **maximise profitability and revenue generation** | p.5 | Objective function |
| C-10 | **Decide: product vs service** focus | p.5 | Required decision |
| C-11 | **Decide: retain existing heating-oil customers vs attract new segments** | p.5 | Required decision |
| C-12 | **Justify both decisions using the forecast**; **weigh trade-offs**; **link each decision to volume and revenue gaps** | p.5 | Reasoning standard |
| C-13 | Portfolio must offer a **consistent retail experience** combined with **MOL's trusted brand in mobility and energy** | p.5 | Brand constraint |
| C-14 | **Leverage existing brand equity and operational strengths; do not start from scratch** | p.5 | Capability constraint |
| C-15 | Company aim: **retain most of its B2C heating-oil customers** | p.4 | Stated goal |
| C-16 | **Inaction is not viable** | p.4 | Stated premise |
| C-17 | **Format: 10-minute presentation + 5-minute Q&A** | p.5 | Delivery |
| C-18 | Data are **indicative and approximate**; actual figures **confidential** | p.5 | Data caveat |
| C-19 | KPIs (FTE, headcount) "only for this case, not representative" | p.5 | Data caveat |

## 2. Operational constraints and resources stated in the case

| ID | Item | Value | Tag |
|---|---|---|---|
| C-20 | Employees | 110 FTE / 125 headcount | [CASE] |
| C-21 | Truck fleet | 20 tanker trucks (type implied: tanker trucks for residential delivery) | [CASE] / [INTERPRETATION] |
| C-22 | Depots/storage | Korneuburg and Graz | [CASE] |
| C-23 | Offices | Vienna (HQ), Graz, Trofaiach | [CASE] |
| C-24 | No own filling-station network in Austria | — | [CASE] |
| C-25 | Business model: trader of finished products only (no refining/production) | — | [CASE] |
| C-26 | Fixed cost base: **logistics-heavy, asset-intensive** | — | [CASE] |
| C-27 | Heating-oil EBITDA: **material, steadily declining, highly volume-driven** | — | [CASE] |
| C-28 | Heating-oil gross margin (wholesale) | **5%** | [CASE] |
| C-29 | Market share | **10%** (market not specified — [INTERPRETATION] most likely the Austrian heating-oil market) | [CASE] |
| C-30 | Product mix 2025 | Diesel & other middle distillates ~60%; petrol ~25%; heating-oil share **not printed** | [CASE] |
| C-31 | Seasonality | Demand peaks in colder months | [CASE] |
| C-32 | Key assets per value chain | storage, transport fleet, digital order/route-management systems | [CASE] |

## 3. Geographic constraints

| ID | Constraint | Tag |
|---|---|---|
| C-33 | Market = **Austria** (national); B2C focus | [CASE] |
| C-34 | Physical footprint concentrated in **Lower Austria (Korneuburg, near Vienna)** and **Styria (Graz, Trofaiach)** | [CASE] |
| C-35 | Regulation **differs by federal state** (some ban new oil boilers earlier) | [CASE] |
| C-36 | [EXT] States with early new-build oil-boiler bans before the federal law: **Burgenland, Lower Austria, Upper Austria, Vienna** ([Parliament, 2020](https://www.parlament.gv.at/PAKT/VHG/BR/I-BR/I-BR_10261/fname_778109.pdf)); Lower Austria's ban applied from **1 Jan 2019** to newly approved buildings ([WKO NÖ](https://www.wko.at/noe/umwelt/oelheizungsverbot)). Salzburg requires a **permit with an alternatives check** when an oil boiler is replaced ([EWO info sheet, Apr 2023](https://www.wko.at/stmk/handel/energiehandel/ewo-infoblatt-oelheizungshaushalte-4-2023-fin.pdf)). | [EXT] |
| C-37 | [EXT] Subsidy demand varies by state: in Nov 2025–Feb 2026 Lower Austria had the most Kesseltausch registrations per day (37), followed by Upper Austria (22) and Styria (18); Vienna and Vorarlberg the fewest ([Parliamentary answer 4612/AB](https://www.parlament.gv.at/dokument/XXVIII/AB/4612/imfname_1755689.pdf)). Lower Austria and Styria are exactly MOL Austria's depot regions. | [EXT] / [INTERPRETATION] |

## 4. Regulatory and policy constraints

| ID | Constraint | Status (19 Dec 2026) | Source |
|---|---|---|---|
| C-38 | Climate neutrality **2040** | [CASE]; [EXT] retained in the 2025 government programme and in the Klimagesetz adopted by the Council of Ministers in 2026 | [ORF 2025](https://orf.at/stories/3386275/), [ORF 2026](https://orf.at/stories/3449882/) |
| C-39 | **CO₂ price €55/t (2025)** | [CASE]; [EXT] fixed €55/t for **2025–2027**, then EU ETS2 market phase from **2028** (postponed one year) | [BMF NEHG](https://www.bmf.gv.at/themen/klimapolitik/carbon-markets/nationales-emissionszertifikatehandelsgesetz-2022-NEHG-2022/entwicklung-und-handelsphasen.html) |
| C-40 | **Ban on fossil heating in new buildings** (EWG) since 29 Feb 2024; replaced ÖKEVG 2019 (oil/coal ban in new buildings since 2020) | [EXT] | [oesterreich.gv.at](https://www.oesterreich.gv.at/de/Gesetzliche-Neuerungen/archiv-bgbl-2024/Erneuerbare-Waerme-Gesetz-EWG), [WKO](https://www.wko.at/oe/wirinstallateure/erneuerbare-waerme-gesetz-kundgemacht) |
| C-41 | **No federal obligation to replace existing oil boilers** — the final EWG does not intervene in the existing stock; the 2022 draft's 2035 oil phase-out was dropped | [EXT] — ⚠️ the case's phrase "phase-out of oil-based heating systems" overstates the current federal legal position for **existing** buildings | [WKO Kärnten](https://www.wko.at/ktn/industrie/erneuerbare-waerme-gesetz-im-nationalrat-beschlossen), [Parliament 212/ME](https://www.parlament.gv.at/gegenstand/XXVII/ME/212) |
| C-42 | Heating oil = **marked gas-oil** with reduced mineral-oil tax: **€98/1,000 L** (≤10 mg/kg sulphur) vs **€397/1,000 L** for diesel with bio-blend | [EXT] | [MinStG §3 (jusline)](https://www.jusline.at/gesetz/MinStG/paragraf/3.pdf), [USP](https://www.usp.gv.at/en/steuern-finanzen/verbrauchsteuern_und_energieabgaben/mineraloelsteuer.html) |
| C-43 | Heating oil is **not covered by the 2026 "Spritpreisbremse"** (temporary mineral-oil-tax cut of up to €67/1,000 L on petrol and diesel) | [EXT] | [USP BGBl 2026](https://www.usp.gv.at/aktuelles/gesetzliche-neuerungen/Bundesgesetzblatt/minstg-ia.html), [news.at/AEA](https://www.news.at/wirtschaft/haushaltsenergie-auch-im-oktober-auf-rekordhoch) |
| C-44 | Product quality: heating oil extra light per **ÖNORM C 1109**; sulphur-free HEL (≤10 ppm) available nationwide since end-2008 | [EXT] | [WKO](https://www.wko.at/handel/energiehandel/heizoel-el-schwefelarm) |
| C-45 | Federal boiler-replacement subsidy (Kesseltausch) **max 30%** of eligible cost; amounts from Nov 2026 / 2027: **€6,000 wood, €5,000 heat pump, €4,000 district heating**; 2027 budget **€179m** for Kesseltausch | [EXT] | [WKO Installateure](https://www.wko.at/wirinstallateure/sanierungsoffensive), [BMLUK](https://www.bmluk.gv.at/themen/klima-und-umwelt/klima/klima-initiativen-und-foerderungen/ufg/sanierung-kesselaustausch-2027.html) |
| C-46 | Heat pumps eligible for subsidy must meet **EHPA quality-label criteria, refrigerant GWP ≤750, flow temperature ≤55 °C** (2026 rules) | [EXT] | [umweltfoerderung.at webinar](https://www.umweltfoerderung.at/fileadmin/user_upload/umweltfoerderung/Webinar_Sanierungsbonus/Webinar_Sanierungsoffensive_2026_Kesseltausch.pdf) |
| C-47 | Trade/installation regulation: heating installation is a regulated trade in Austria (Installateur) | [ASSUMPTION — general knowledge; not verified in this research] | — |
| C-48 | HVO availability in Austria expected to be **restricted in 2026** (issue raised to ministries) | [EXT] | [WKO Kärnten](https://www.wko.at/ktn/handel/energiehandel/update-zum-uba-schreiben-zu-hvo) |

## 5. Financial constraints and evaluation criteria

### 5.1 ROI requirement — interpretation [INTERPRETATION]/[CALC]
The case states "a minimum 10–15% return on investment (ROI)" without defining ROI. Possible readings (to be fixed explicitly in the solution):

| Reading | Formula | What €50m implies |
|---|---|---|
| Annual ROI (accounting) | Annual profit attributable to investment ÷ €50m | €5.0m–€7.5m per year [CALC: 0.10×50; 0.15×50] |
| Cumulative ROI over 5 years | (Σ profits 2026–2030 − €50m) ÷ €50m | Σ profits ≥ €55m–€57.5m over 5 years |
| IRR/hurdle rate | NPV = 0 at 10–15% | requires a cash-flow model |

Recommended practice: **state the definition used**, show sensitivity to the other definitions, and make clear whether the profit metric is EBITDA, EBIT or net cash flow.

### 5.2 Revenue-replacement target [INTERPRETATION]
"Replace the projected loss of heating-oil revenue over the next five years" can mean (a) annual revenue in 2030 ≥ annual revenue lost by 2030 vs a base year, or (b) cumulative replacement over 2026–2030. The **base year** must be chosen (2025 per case data). Also clarify whether **gross margin** (not only revenue) should be replaced — the objective "maximise profitability" implies margin matters.

### 5.3 Profitability constraints
- Heating-oil wholesale gross margin **5%** [CASE] — low-margin, volume business; replacement businesses with higher gross margin can replace **gross profit** with far less revenue. [INTERPRETATION]
- Fixed cost base is heavy [CASE] → **stranded-cost risk** at depots/fleet if volume falls. [INTERPRETATION]

### 5.4 Likely evaluation criteria (implicit, from case wording) [INTERPRETATION]
1. Quality and transparency of the forecast (data-driven, uses provided statistics, legislation and targets).
2. Clear quantification of revenue and gross-margin impact.
3. Explicit decisions A (product/service) and B (retain/new) with forecast-linked justification.
4. Trade-off analysis linked to the volume/revenue gap.
5. Financial viability: within €50m; ≥10–15% ROI.
6. Strategic fit: MOL brand, consistent retail experience, existing capabilities.
7. Presentation clarity within 10 minutes; robustness in 5-minute Q&A.

## 6. Tensions and trade-offs embedded in the brief

| ID | Tension | Why it matters |
|---|---|---|
| T-01 | "Retain most heating-oil customers" (company aim) vs "choose retain **or** new segments" | Must explain how the choice relates to the stated aim. |
| T-02 | "Maximise revenue **and** profitability" | Revenue replacement at 5% margin vs higher-margin services: different answers. |
| T-03 | "Pivot away from heating oil" vs heating oil still generating material EBITDA | Harvest vs exit timing. |
| T-04 | "Consistent retail experience" / "brand in mobility" vs **no retail network in Austria** | MOL brand awareness in Austria may be limited; MOL exited Austrian retail stations by 2015 ([WKO](https://www.wko.at/ktn/industrie/mineraloelindustrie/tankstellenstatistik-2016.pdf)). |
| T-05 | "Residential market" forecast vs provided data that are **total** heating gas-oil (all users) | Base must be defined. |
| T-06 | Forecast "based on data provided" vs provided data contain errors (see DATA_GAPS G-01–G-05) | Use official data with disclosure, or use case data with caveat. |
| T-07 | Short horizon (2030) vs policy milestones beyond (ETS2 2028+, climate neutrality 2040) | Back-end of the forecast is exposed to ETS2 price uncertainty. |
| T-08 | Product (hardware, capex, working capital, subsidy-dependent) vs service (recurring, labour-intensive, needs qualified installers) | Directly affects ROI profile. |

## 7. Small details that are easy to miss
1. The heating-oil share of total volume (2025) is **blank** in the KPI table. [CASE]
2. Gross margin 5% is labelled "**wholesale** heating oil", although the segment discussed is **B2C**. [CASE] — unclear whether the 5% applies to B2C deliveries.
3. "Market share 10%" — market not specified. [CASE]
4. "Ft, headcount" disclaimer: employee numbers are not representative. [CASE]
5. The text calls 2024's change "−17%", but the chart values give −14.6%. [CASE] / [CALC]
6. The 2025 number is rounded (712,000); the others are exact to the tonne. [CASE]
7. The petrol + diesel reference (7.23 Mt, 2024) is **market size**, not MOL revenue — must not be mixed. [CASE]
8. The case says depots are "Korneuburg and Graz", offices "Vienna, Graz, Trofaiach"; [EXT] industry lists show product tank storage >1,000 m³ also exists in **Trofaiach** (operator not named) ([WKO basis press info](https://www.wko.at/industrie/energierohstoff-kraftstoff/basis-presseinformationen)).
9. Heating oil is called "coloured diesel" with a **tax subsidy** — any switch to a different product changes the tax position. [CASE]/[EXT]
10. The case says the heating-oil segment is "**non-core**" yet "**margin-attractive**". [CASE]
11. Units: case volumes are in **tonnes**; retail prices are quoted per **litre**; density conversion needed (HEL ≈ 0.82–0.86 kg/L — [ASSUMPTION] 0.845 used for illustration). [CALC]
12. The presentation is **10 minutes** — the forecast and financials must be presentable in a few slides. [CASE]

## 8. Assumptions currently required to proceed (see DATA_GAPS for full list)
- A-01: ROI definition (annual vs cumulative vs IRR).
- A-02: Base year 2025; base volume (case 712,000 t vs official 719,202 t).
- A-03: MOL Austria heating-oil volume = 10% × market.
- A-04: Price per litre/tonne for revenue (case gives none).
- A-05: Density for t ↔ L.
- A-06: 5% gross margin applies to MOL Austria's heating-oil revenue.

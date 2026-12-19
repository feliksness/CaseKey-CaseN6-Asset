# INDUSTRY_AND_MARKET_RESEARCH.md — Austrian heating-oil market and the residential heat transition

> Tags: **[CASE]** · **[EXT]** · **[EXT-SEC]** · **[CALC]** · **[ASSUMPTION]** · **[INTERPRETATION]**. Cut-off 19 Dec 2026. Quantitative tables are in `FINANCIAL_DATA.md`; this file explains structure, drivers and regulation.

---

## 1. Industry definition and value chain

### 1.1 Product
- Residential heating oil in Austria = **Heizöl extra leicht (HEL)**, statistically "Gasöl für Heizzwecke" (heating gas-oil), a **marked (red-dyed) gas-oil** taxed at a reduced mineral-oil-tax rate. [CASE]/[EXT] ([MinStG §3](https://www.jusline.at/gesetz/MinStG/paragraf/3.pdf))
- Quality standard **ÖNORM C 1109**; sulphur-free HEL (≤10 ppm), developed for condensing oil boilers, has been available across Austria since end-2008 ([WKO](https://www.wko.at/handel/energiehandel/heizoel-el-schwefelarm)).
- Distinct from **Heizöl Leicht / Schwer (ÖNORM C 1108)**, used in larger installations (hospitals, hotels, industry) — ([WKO](https://www.wko.at/handel/energiehandel/heizoel-leicht-und-schwer)). Volumes are small (HEIZÖLE total ~11,600 t Jan–Jul 2025) ([Verbrauchsstatistik](https://www.wko.at/oe/industrie/mineraloelindustrie/verbrauchsstatistik-erdoelprodukte-2025.pdf)).

### 1.2 Supply side in Austria [EXT]
- **One refinery**: OMV Schwechat, which produced ~55% of domestic oil-product demand; it processed ~8.1 Mt crude to make ~6.9 Mt products for the Austrian market ([AK Wien Branchenreport Mineralöl 2025](https://wien.arbeiterkammer.at/service/studien/WirtschaftundPolitik/branchenanalysen/Branchenanalyse-Mineraloel-2025-final.pdf)). The rest is imported (MOL refineries in HU/SK are natural sources for MOL Austria — [INTERPRETATION]).
- **Storage**: OMV depots (Lobau, St. Valentin, Graz, Lustenau) plus product depots of Eni, MOL, ETLB, TBG; depots >1,000 m³ in Graz, Linz, Salzburg, Klagenfurt, Fürnitz, Zirl, **Korneuburg and Trofaiach** ([WKO/FVEK](https://www.wko.at/industrie/energierohstoff-kraftstoff/basis-presseinformationen)).
- **Emergency stocks** held by Erdöl-Lagergesellschaft (ELG); in March 2026 the economy minister said Austria was well prepared for an oil crisis via compulsory reserves ([ORF](https://orf.at/stories/3428431/)).
- The industry association expects the dense network of tank farms to be **adapted step by step to falling demand** ([FVEK Branchenreport 2025](https://www.wko.at/oe/industrie/energierohstoff-kraftstoff/branchenreport-mineraloelindustrie-2025.pdf)). The association renamed itself from FVMI to **FVEK** (Energy-raw-materials and Fuels Industry) from 1 Jan 2026 ([Branchenreport 2024](https://www.wko.at/oe/industrie/mineraloelindustrie/branchenreport-mineraloelindustrie-2024.pdf)).

### 1.3 Distribution to households [CASE]/[INTERPRETATION]
- Tanker-truck delivery to household tanks; typical minimum orders 500–1,000 L; neighbourhood bulk-buying groups common ([Geldmarie](https://www.geldmarie.at/energiesparen/heiz%C3%B6l-kaufen.html)) [EXT-SEC].
- Deliveries are **seasonal and price-driven** (fill-ups in summer/autumn; deferral when prices spike) — visible in WIFO quarterly data and the 2026 monthly pattern (`FINANCIAL_DATA.md` §1.2, §1.5).
- Online price comparison/ordering is established (e.g., HeizOel24.at, EnergieDirect online ordering).

---

## 2. Market size and trend

| Measure | Value | Source |
|---|---|---|
| 2025 deliveries, official (all heating gas-oil) | 719,202 t (+3.35%) | [Verbrauchsstatistik Dec 2025](https://www.wko.at/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2025.pdf) |
| 2025, case / FVMI estimate | 712,000 t (+2.3% per FVMI) | [CASE]; [FVMI](https://www.wko.at/tirol/industrie/energierohstoff-kraftstoff/fvmi-dieselverbrauch-weiterhin-ruecklaeufig) |
| 2024 official | 695,885 t (−14.1%) | as above |
| Long run | 1,232,556 t (2013) → 719,202 t (2025): −42% [CALC] | Verbrauchsstatistik series |
| Market value 2025 (retail, excl. VAT) | ≈ €778m [CALC] | FINANCIAL_DATA §1.6 |
| H1 2026 | −27.6% YoY | [Verbrauchsstatistik 2026](https://www.wko.at/oe/industrie/energierohstoff-kraftstoff/verbrauchsstatistik-erdoelprodukte-2026.pdf) |

**Pattern** [INTERPRETATION]: decline is **non-linear and noisy** — weather, price and stock-building cause year-to-year swings (+6.2% in 2020, −17.1% in 2021, −14.1% in 2024, +3.4% in 2025). A 2026–2030 forecast should separate the **structural driver** (number of oil-heated households and their efficiency) from **cyclical/price/weather** effects.

### 2.1 Why 2025 rose [EXT-SEC]
A consumer-finance site attributes the 2025 uptick partly to a **colder year** than prior years and notes that the "dying out" of oil households is slower than headline declines suggested ([Geldmarie](https://www.geldmarie.at/ad-hoc/25107918-verbrauch-diesel-benzin-heiz%C3%B6l-%C3%B6sterreich-2025.html)). The FVMI release itself does not mention weather. Heating-degree-day data were **not** collected in this research (gap G-14).

---

## 3. Structural demand drivers

### 3.1 Installed base of oil heating [EXT]

| Indicator | Value | Source |
|---|---|---|
| Primary heating systems, all fuels (main residences) | 4.14m (2023/24) | Statistik Austria via [Geldmarie](https://www.geldmarie.at/ad-hoc/25074918-heizsysteme-heizungen-in-oesterreich-2025.html) |
| Oil as primary system | 443,000 households (≈11%) 2023/24; −74,000 vs 2021/22 | Statistik Austria via [topagrar](https://www.topagrar.com/energie/news/holz-ist-klare-nummer-eins-bei-osterreichs-haushalten-20014562.html) |
| Oil systems two decades ago | ~911,000–934,000 | topagrar; Geldmarie |
| New oil boilers per year | ~1,000 | topagrar |
| Share of household space heat from oil | ~16% (2023/24), 19% (2021/22) | topagrar; [Biomasseverband 2023](https://www.biomasseverband.at/wp-content/uploads/2023-09-11_PA_Raumwaerme-Haushalte-2021_22_FINAL.pdf) |
| Second homes (not in survey) | ~900,000 (heating systems not captured) | topagrar |
| Oil heating in service buildings | ~100,000 (2022 gov. estimate) | [RV 1773](https://www.parlament.gv.at/dokument/XXVII/I/1773/fname_1479041.pdf) |

[CALC] The 2021/22→2023/24 change (−74,000 in two years ≈ −14.3%, ≈ −7.4% p.a.) is a key structural anchor for forecasting household numbers.

### 3.2 Competing heating technologies (stock and flow) [EXT]

| Technology | Stock 2023/24 (main residences) | Recent flow | Source |
|---|---|---|---|
| District heating | 1.33m | +~115,000 vs 2021/22 | Geldmarie |
| Natural gas | ~844,000 (945,000 in 2020) | ~81,000 new gas heaters in prior 3 years | Geldmarie; topagrar |
| Wood/biomass (central) | ~669,000–670,000 | 31,167 biomass boilers sold 2024 (+96%) | Geldmarie; [Marktstatistik 2024](https://nachhaltigwirtschaften.at/resources/nw_pdf/schriftenreihe-2025-23b_marktstatistik-2024-kurzfassung.pdf) |
| Heat pumps (incl. solar) | ~590,000 | 45,872 heating heat pumps sold 2024; Branchenradar expects ~29,200 in 2026 (−18%), existing-building installations −23% | topagrar; Marktstatistik; [TT](https://www.tt.com/artikel/30948670/energiewende-auf-der-bremse-waermepumpen-und-photovoltaik-verlieren-an-schwung) |
| Electric heating | 258,000 | — | Geldmarie |

Additional heat-pump series (association "Wärmepumpe Austria" via press): ~50,000 units 2022, 43,000 2023, 46,000 2024 ([Salzburger Nachrichten](https://www.sn.at/leben/wohnen/wie-zukunft-172909336)). [EXT-SEC]

### 3.3 Economics of switching (drivers) [EXT]
- **CO₂ price**: €55/t (2025–2027) ≈ 17 ct/L incl. VAT on heating oil [CALC]; ETS2 from 2028 may move it (see §4.3).
- **Price shock 2026**: HEL +60–70% YoY (Sep–Oct 2026) vs pellets +38.8%, district heating +6.5%, gas +16.2%, electricity −7.0% (Oct 2026, AEA index) ([news.at](https://www.news.at/wirtschaft/haushaltsenergie-auch-im-oktober-auf-rekordhoch)). Relative economics moved strongly **against oil** in 2026. [EXT]
- **Subsidies**: up to 30% of cost (federal), plus state top-ups possible ([oesterreich.gv.at](https://www.oesterreich.gv.at/de/themen/umwelt_und_klima/energie_und_ressourcen_sparen/1/sanierungsoffensive)).
- **Headwinds to switching**: subsidy stop-go (federal "Raus aus Öl & Gas" suspended in 2025; 2026 budget exhausted by July; rate cut to 30%); electricity price index ÖSPI up ~45% since 2024; new grid-tariff design adds uncertainty ([TT/Branchenradar](https://www.tt.com/artikel/30948670/energiewende-auf-der-bremse-waermepumpen-und-photovoltaik-verlieren-an-schwung)).
- **Efficiency**: industry notes technical improvements mean households need less oil ([FVEK](https://www.wko.at/stmk/industrie/energierohstoff-kraftstoff/2024-wurde-erneut-weniger-diesel-und-heizoel-verbraucht)); the oil-industry lobby argues modernising to condensing boilers saves up to 40% ([WKO Energiehandel folder](https://www.wko.at/oe/handel/energiehandel/energiewende-folder-web.pdf)) [EXT-SEC — advocacy].
- Legacy cost reference (2018, Lower Austria agency): typical single-family home heating with oil ~€2,390/season vs pellets ~€1,400 vs ground-source heat pump ~€1,050 ([NÖ Landeskorrespondenz](https://noe.gv.at/noe/pressAnnouncement/getPdf/95558)) — dated; for illustration only.

---

## 4. Regulation and policy

### 4.1 Federal heating law [EXT]

| Instrument | Content | Status |
|---|---|---|
| **ÖKEVG 2019** (Ölkesseleinbauverbotsgesetz) | Ban on oil/solid-fossil central-heating boilers in **new buildings** from 1 Jan 2020 | In force 2020–Feb 2024; replaced by EWG ([Parliament](https://www.parlament.gv.at/aktuelles/pk/jahr_2019/pk0945)) |
| **EWG** (Erneuerbare-Wärme-Gesetz) | Ban on installing systems able to run on fossil fuels in **new buildings** (oil, coal **and gas**); no intervention in existing buildings; repairs of existing systems allowed | In force **29 Feb 2024** ([oesterreich.gv.at](https://www.oesterreich.gv.at/de/Gesetzliche-Neuerungen/archiv-bgbl-2024/Erneuerbare-Waerme-Gesetz-EWG); [WKO](https://www.wko.at/ktn/industrie/erneuerbare-waerme-gesetz-im-nationalrat-beschlossen)) |
| EWG **draft 2022** (not enacted in this form) | Phase-out of oil, LPG and coal heating by **2035**; gas by **2040**; renewables mandate on boiler replacement from 2022 | Dropped from final law ([Parliament 212/ME](https://www.parlament.gv.at/gegenstand/XXVII/ME/212)) |
| Opposition proposal "EWG 2040" | Green party motion to legislate a fossil heating phase-out | Motion only ([Parliament A/998](https://www.parlament.gv.at/dokument/XXVIII/A/998/fname_1771832.pdf)) |
| **Klimagesetz** (Climate law) | Keeps climate-neutrality-2040 target; Greens criticise lack of concrete oil/gas exit measures | Adopted by Council of Ministers 2026 ([ORF](https://orf.at/stories/3449882/)); parliamentary status at cut-off not verified |

**Key implication for forecasting** [INTERPRETATION]: existing oil boilers may legally continue to operate and be **repaired** (and, outside specific state rules, replaced like-for-like — verify per state). The case's "phase-out of oil-based heating systems" is therefore driven by **economics, subsidies, new-build bans and state rules**, not by a federal end-date.

### 4.2 Federal states (Länder) [EXT]
- Before the federal ban, **Burgenland, Lower Austria, Upper Austria and Vienna** had or were about to have new-build bans ([Parliament 2020](https://www.parlament.gv.at/PAKT/VHG/BR/I-BR/I-BR_10261/fname_778109.pdf)). **Lower Austria** banned oil boilers in new buildings approved from 1 Jan 2019; replacement of existing approved boilers remained allowed ([WKO NÖ](https://www.wko.at/noe/umwelt/oelheizungsverbot)).
- **Salzburg**: replacing an oil boiler requires a permit including an alternatives check ([EWO 2023](https://www.wko.at/stmk/handel/energiehandel/ewo-infoblatt-oelheizungshaushalte-4-2023-fin.pdf)).
- **Upper Austria**: state subsidies only for climate-friendly systems for years ([Bundesrat debate 2024](https://www.parlament.gv.at/dokument/BR/BRSITZ/963/A_-_14_04_08_00316080.pdf)).
- Current state-by-state rules for existing buildings in 2026: **not systematically collected** (gap G-13).

### 4.3 Carbon pricing [EXT]

| Year | Austrian national CO₂ price (NEHG) | Notes |
|---|---|---|
| 2022 | €30/t | from Oct 2022 |
| 2023 | €32.50/t | originally €35 |
| 2024 | €45/t | |
| 2025 | **€55/t** | [CASE] |
| 2026–2027 | €55/t (fixed-price phase extended; legally the 2025 price continues) | [BMF](https://www.bmf.gv.at/themen/klimapolitik/carbon-markets/nationales-emissionszertifikatehandelsgesetz-2022-NEHG-2022/entwicklung-und-handelsphasen.html); [ICAP](https://icapcarbonaction.com/system/files/ets_pdfs/icap-etsmap-factsheet-122.pdf) |
| from 2028 | **EU ETS2 market phase** (postponed one year from 2027) | [BMF](https://www.bmf.gv.at/themen/klimapolitik/carbon-markets/nationales-emissionszertifikatehandelsgesetz-2022-NEHG-2022/entwicklung-und-handelsphasen.html); [WKO NÖ](https://www.wko.at/noe/transport-verkehr/spedition-logistik/verschiebung-ets-2) |

ETS2 price expectations vary widely: an academic presentation for the transport ministry modelled ~€71/t CO₂ in 2030 under strong complementary policies, higher under weak policies ([Stagl, BMIMI](https://www.bmimi.gv.at/dam/jcr:ecba49bb-6263-48c5-a2db-930db695a203/Sigrid_Stagl.pdf)); opposition politicians cited €250–340/t in a parliamentary debate (political claim, not a forecast) ([Parlament](https://www.parlament.gv.at/dokument/XXVIII/NRSITZ/85/A_-_18_49_09_00988161.pdf)). Comparator: Germany keeps a €55–65/t corridor in 2026 and 2027 ([Bundestag](https://dserver.bundestag.de/btd/21/086/2108626.pdf)).

### 4.4 Subsidies [EXT] → details in `FINANCIAL_DATA.md` §6 and `EXTERNAL_RESEARCH.md` §3.

### 4.5 Taxation [EXT]
- HEL mineral-oil tax €98/1,000 L vs diesel €397/1,000 L ([MinStG](https://www.jusline.at/gesetz/MinStG/paragraf/3.pdf)).
- 2026 "Spritpreisbremse" cut tax on petrol/diesel by up to €67/1,000 L via ordinance; **heating oil excluded** ([USP](https://www.usp.gv.at/aktuelles/gesetzliche-neuerungen/Bundesgesetzblatt/minstg-ia.html); [BMF ordinance](https://www.bmf.gv.at/dam/jcr:9216f1c3-7c16-41a3-acaf-7298189b9d31/EB_TreibstoffpreisabfederungsV_Oktober_2026_Unt.pdf)).

### 4.6 Low-carbon liquid fuels (HVO/XtL) [EXT]
- Industry body EWO ran HVO field tests in existing oil boilers and reports they work ([WKO NÖ Fachtagung](https://www.wko.at/noe/news/fachtagung-am-heldenberg); [EWO](https://www.wko.at/stmk/handel/energiehandel/ewo-infoblatt-oelheizungshaushalte-4-2023-fin.pdf)).
- A ministry-commissioned study concludes cheaper alternatives to "green" oil heating exist and that green oil should be reserved for hard-to-decarbonise uses ([BMWET "Grünes Öl"](https://www.bmwet.gv.at/Services/Publikationen/publikationen-energie/gruenes_oel.html)).
- Trade bodies flagged **limited HVO availability in Austria in 2026** ([WKO Kärnten](https://www.wko.at/ktn/handel/energiehandel/update-zum-uba-schreiben-zu-hvo)).
- Germany: 2026 building-law reform scrapped the 65%-renewables rule, re-allowed oil/gas boilers, and introduced a rising bio-share requirement ("Biotreppe") for new oil/gas boilers from 2029 and a green-fuel quota for suppliers ([Vattenfall](https://www.vattenfall.de/infowelt-energie/nachhaltig-heizen/heizungsgesetz); [Verbraucherzentrale NRW](https://www.verbraucherzentrale.nrw/wissen/energie/erneuerbare-energien/foerderung-erneuerbarer-energien-fuer-heizung-und-warmwasser-10773)). Not applicable in Austria; a precedent only.

---

## 5. Competitive landscape [EXT]
See `COMPANY_PROFILE.md` §A6 for the list. Structural observations:
- Heating-oil distribution is **fragmented**: majors/refiners (OMV), cooperatives (GENOL/WAV — RWA), regional independents (Roth, Turmöl/Doppler, many local dealers), online brokers. No public market-share data found.
- Competitors already **diversify** into adjacent B2C heat products: WAV sells pellets, stoves, solid fuels; Roth sells pellets; EnergieDirect markets heat, mobility and PV solutions ([RWA](https://rwa.at/en/energy+2500+++1047); [citiesapps/Roth](https://citiesapps.com/pages/roth-energie-gmbh); [Herold/EnergieDirect](https://www.herold.at/gelbe-seiten/graz/plMNG/energiedirect-austria-gmbh/)).
- In the **replacement** market, the competitors are different: installers (Installateure), heat-pump and boiler manufacturers, utilities with district heating and energy services, PV installers.

---

## 6. Benchmarks
| Benchmark | Value | Source |
|---|---|---|
| Heat-pump sector turnover per unit sold (2024) [CALC] | ≈ €31,000 per heating-HP-equivalent (€1,717m ÷ 55,367 all HP units) — ⚠️ turnover includes exports and components; rough only | Marktstatistik 2024 |
| Branchenradar 2026: manufacturer/dealer revenue per unit [CALC] | ≈ €8,700 (€255m ÷ 29,200) — equipment level only | TT |
| Federal subsidy per heat pump | €5,000 max (30% cap) → implies eligible cost ≥ €16,700 to receive full amount [CALC] | WKO |
| MOL Consumer Services non-fuel margin share | 35.6% (Q4 2025) | [MOL](https://www.kurzy.cz/tema/9946578.html) |
| Typical heating-oil delivery per household (implied) | ~1,900 L/yr (upper bound) [CALC] | FINANCIAL_DATA §5 |

---

## 7. Opportunities and threats — evidence list (no recommendations)

**Opportunity evidence**
- Large residual base: 443,000 oil-heated main residences (2023/24) plus service buildings and second homes. [EXT]
- Switching continues with public money (€179m Kesseltausch budget 2027) and 2026 prices strongly penalise oil. [EXT]
- MOL Group targets growth in Consumer Services and low-carbon capex. [EXT]
- MOL Austria's depot regions (Lower Austria, Styria) show the highest subsidy-registration activity. [EXT]

**Threat evidence**
- Policy-driven decline; new-build ban for all fossil heating; climate neutrality 2040. [CASE]/[EXT]
- ETS2 from 2028 with uncertain price. [EXT]
- Heat-pump and PV markets contracting in 2026 (subsidy cuts, electricity prices) — affects the attractiveness and timing of replacement businesses. [EXT]
- Competitors already present in adjacent heat products; installer capacity is a bottleneck [ASSUMPTION — not verified].
- Supply-side risk for MOL refining (Danube fire; end of Russian crude by end-2027). [EXT]

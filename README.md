# Gateshead Economic Intelligence Catalogue

Interactive HTML dashboards exploring open ONS datasets for **Gateshead borough** and the wider **North East of England**. Catalogued by ONS topic. An independent, unofficial project.

Each dashboard is a single self-contained HTML file — open it directly in any modern browser, or browse the live versions via [GitHub Pages](#enabling-github-pages) once enabled. The site's landing page is [`index.html`](index.html).

The site wears **one civic-style skin** (PT Sans, `#045a90` blue, `#252525` masthead, square corners) over a River Tyne / Gateshead Quays hero, and every dashboard wears the same skin — one font, one colour scheme across the whole product line. The landing page renders from **[`catalog.json`](catalog.json)** — the single source of truth for the product list — with a **Pinned section** first (products flagged `"pinned": true`), then the ONS-topic sections, plus **live search**; every product carries a shared brand bar with a **copy-direct-link** button. To add a product: drop the HTML in its topic folder, add an entry to `catalog.json`, and paste the brand bar (`assets/brand-bar.html`) after `<body>`. Shared assets live in [`assets/`](assets/).

> **⚠ Experimental analytical products — not official statistics.** These dashboards are built from published official statistics, but the derived measures (ranks, quartiles, indices, better/worse directions) are the author's analytical judgements and the models are experimental. Treat with caution and verify figures against the source releases before using them to inform decisions. Assumptions, verification records and known limitations: [ANALYTICAL-ASSURANCE.md](ANALYTICAL-ASSURANCE.md).

## Catalogue

Comparator groups used throughout: the **NEMSA seven** (the seven councils of the North East Mayoral Strategic Authority), the ONS economic statistical neighbours, and the North East region.

| ONS topic | Dashboard | Theme | Size |
|---|---|---|---|
| **Economy** | [NOMIS Quick Look](economy/nomis-quick-look.html) | The most-run NOMIS queries for Gateshead answered on one page - claimant count, BRES employees, jobs density, population estimates, UK Business Counts and the Annual Population Survey at their latest published edition, with full breakdowns, confidence intervals drawn on every survey estimate, one-click copy in the house citation format, and a edition flag on every dataset | 72 KB |
| **Economy** | [GVA 2024](economy/gva-2024.html) | Balanced GVA 1998–2024 (23 September 2026 release) in cash and real terms, industry structure, NEMSA seven and statistical neighbours, all-authority league table, revisions against the previous edition | 385 KB |
| **Economy** | [Productivity 2024](economy/productivity-2024.html) | GVA per hour worked and per filled job 2002–2024 (24 November 2026 release), trends explorer, growth by period, rankings of every UK authority, NEMSA seven, wider North East and statistical neighbours, revisions, written narrative | 768 KB |
| **Economy** | [What Goes With Higher Productivity](economy/gateshead-productivity-model-2026.html) | Regression model of GVA per hour across 290 English councils on the 1 December 2026 LEA freeze data: what goes with higher productivity, change within councils, each measure and the whole model charted with Gateshead highlighted, Gateshead against expectation, What If and industry mix calculators, [technical note](economy/gateshead-productivity-model-2026-technical-note.html) with worked example; code on request | 339 KB |
| **Economy** | [Gateshead Economic Forecasts](economy/gateshead-forecasts-2026.html) | Forecasts of six measures for Gateshead, the NEMSA area and England on the 1 December 2026 LEA freeze data, with 50%, 80% and 95% bands, the test against simple rules and the track record, [technical note](economy/gateshead-forecasts-2026-technical-note.html) with worked example; code on request | 117 KB |
| **Economy** | [Productivity & GVA](economy/productivity.html) | Balanced GVA (current price & real), output per hour / per job, sectors, concentration risk, benchmarking vs NE / UK / statistical neighbours | 0.49 MB |
| **Economy** | [GDHI — explorer + per-head benchmarking](economy/gdhi.html) | Gross Disposable Household Income — official per-head benchmarking 1997–2023 (NEMSA seven, ONS economic statistical neighbours, 361-LAD league table) plus the small-area explorer: UK regional accounts, LSOA choropleth, inequality | 9.4 MB |
| **Economy** | [ELS scorecard — all local indicators](economy/els-scorecard.html) ⭐ | Every ONS Explore Local Statistics indicator with Gateshead data — 88 indicators, 10 domains — ranked/quartiled vs all UK LADs, benchmarked vs England/UK, NE, the NEMSA seven and statistical neighbours, with per-indicator Explore view | 290 KB |
| **Business, industry and trade** | [Creative Industries (CCIS)](business-industry-trade/creative-industries.html) | DCMS creative sector businesses / employment / GVA across the 7 NEMSA local authorities | 92 KB |
| **Business, industry and trade** | [Town Centre Activation Value Model](business-industry-trade/meanwhile-use-value-model.html) (in development) | Calculator and downloadable Excel model valuing meanwhile use of a vacant unit against its public cost, to the MHCLG Appraisal Guide and Green Book (2026); version 0.3, simplified, revised Green Book discount rates | 128 KB |
| **People, population and community** | [Gateshead Built-Up Areas](people-population-community/built-up-areas.html) | Population, house prices, employment, visitor economy for 7 BUAs inside Gateshead | 1.35 MB |
| **People, population and community** | [Gateshead Deprivation (IMD 2025)](people-population-community/indices-of-deprivation-2025.html) | Indices of Deprivation 2025 — 22 wards & 126 neighbourhoods ranked, domain ranks, social-value targeting matrix | 0.66 MB |
| **Employment and labour market** | [Employer Skills Survey 2024](employment-labour-market/employer-skills-survey-2024.html) | DfE ESS 2024 — North East vs England's 9 regions: vacancies, skills gaps, training, apprenticeships, future skill needs, AI | 36 KB |
| **Performance and outcomes** | [Local Outcomes Framework comparator](performance-outcomes/lgof-comparator.html) ⭐ | Gateshead on MHCLG's Local Outcomes Framework (first edition, 1 July 2026) — all 16 outcomes, 112 live metrics assembled from 12 publishers' own releases into 137 series, against six switchable comparator groups. Median, rank, quintile and a CI-based better/worse reading per metric across all 132 English single-tier authorities; ranked comparator charts with confidence whiskers, trends, and a data-currency panel from the quarterly edition sweep. A comparator, not a performance assessment | 1.05 MB |

---

## Economy - GVA 2024 dashboard

[`economy/gva-2024.html`](economy/gva-2024.html)

Gateshead's gross value added from 1998 to 2024, built on the ONS balanced GVA release of 23 September 2026. That release adds 2024 and revises every earlier year, with new deflation methods and the ITL25 geography, so this is a separate product from the 2023 Productivity & GVA dashboard rather than an update to it.

| Tab | What it shows |
|---|---|
| Overview | Headline figures, cash against real GVA, real GVA since 2019 against the North East, England and the UK, generated key findings |
| GVA & Growth | Real GVA index since 1998, annual real growth, growth by period |
| Sectors | GVA by industry, real growth by industry, industry mix against the North East and UK, GVA per employee job (with BRES 2024), concentration, business base (UK Business Counts 2025) |
| Benchmarking | Real growth since 2019 for the NEMSA seven and the ONS economic statistical neighbours, official GDP per head, comparator scorecard |
| National League | Distribution of real growth across every local authority with data, fastest and slowest, sortable league table |
| Revisions | This edition against the previous one (published 17 April 2025) for Gateshead and the NEMSA seven |

ONS has suppressed the whole series for 51 of 361 local authorities (all of Wales and parts of South West England and Scotland) while it fixes an error converting to ITL25 geography, and expects to publish the complete dataset within four to six weeks. Seven of Gateshead's twenty economic neighbours are affected. They are shown as suppressed and left out of every rank. The build is `pipelines/gva-2024` (`build_data.py` then `bundle.py`), so the complete dataset drops in by re-running it. Productivity for 2024 is in the Productivity 2024 dashboard.

## Economy - Productivity 2024 dashboard

[`economy/productivity-2024.html`](economy/productivity-2024.html)

Gateshead's labour productivity from 2002 to 2024, built on the ONS release Regional and subregional labour productivity, UK: 2024 (24 November 2026). The release adds 2024, revises every earlier year and is the first to constrain local hours and jobs to the ONS component approach to UK labour input, which raises pound levels in almost every year. That is why this is a separate product from the 2023 Productivity & GVA dashboard rather than an update to it.

| Tab | What it shows |
|---|---|
| Overview | Headline figures, the UK = 100 index against the NEMSA area and North East region, Gateshead's England rank over time, generated key findings |
| Narrative | A written account of the release for Gateshead, every number generated from the embedded data |
| Trends | Explorer with eight measures, four comparator groups, a group median and any UK authority added by name, plus labour input and hours per job |
| Growth | Growth by period for any measure and comparator group, a real growth decomposition (GVA, hours, output per hour) and the indicative real series |
| Rankings | Distribution across English authorities, English combined authorities, and a filterable, sortable league table of every UK authority |
| Revisions | This edition against the previous one (19 June 2025) for Gateshead, the wider North East and the statistical neighbours |

Local authority figures are published current price and smoothed only. Real growth for local authorities is our indicative calculation (chained volume GVA from the complete September 2026 regional accounts over published hours) and is labelled as such everywhere. The build is `pipelines/productivity-2024` (`build_data.py` then `bundle.py`).

## Economy — Productivity & GVA dashboard

[`economy/productivity.html`](economy/productivity.html)

Interactive dashboard of **Gateshead's productivity and gross value added**, built to answer where the borough's economy is growing, where it is at risk, what its biggest sectors are, and how it benchmarks against the North East, the UK and its statistical neighbours.

### What's in it

| Tab | What it shows |
|---|---|
| Overview | Headline scorecards (GVA £5.04bn current / £4.66bn real, £32.16 per hour, £49,663 per job, 96,600 jobs), the two-decade relative-decline chart (UK = 100), nominal-vs-real GVA, and six generated key-finding cards |
| GVA & growth | Current prices vs chained-volume (real) GVA, real growth indexed against the NE and UK (1998 = 100), and growth by period — the "growth is mostly inflation" story (real GVA is still below its 2006 peak, +0.4% over the last decade) |
| Sectors | Biggest sectors by GVA, real growth by sector, sector mix vs UK & NE, **sector value-per-job** (GVA ÷ BRES jobs vs England), concentration metrics (top-3 / top-5 share, HHI, public-facing share) and the UKBC business base by size and sector |
| Productivity | GVA per hour and per filled job (£) vs NE average and UK, the UK = 100 index trajectories, jobs & total hours, and the productivity gap expressed in money (~£1.6bn/yr vs UK output-per-job) |
| Benchmarking | ONS **economic** statistical nearest neighbours — productivity scatter (per hour vs per job), per-job ranking, and a sortable scorecard with UK and NE reference rows |
| National & league | Gateshead's place in the national distribution of output-per-job (ranked ~315/361), fastest- and slowest-growing local authorities, and a searchable, region-filterable league table of all 360+ UK LADs |

### Metrics

- **GVA, current prices** — cash value added by industry (£m), includes inflation; for single-year area comparison.
- **GVA, chained volume measures (CVM)** — real value added in 2022 money; for tracking growth over time.
- **GVA per hour worked** and **GVA per filled job** — ONS smoothed, current-price subregional productivity.

### Data sources

- **GVA** — ONS, *Regional gross value added (balanced) by industry: local authorities by ITL1 region* (released 17 Apr 2025; 1998–2023). All twelve ITL1-region workbooks are used to build UK and England aggregates and the national league table.
- **Productivity** — ONS, *Subregional productivity: labour productivity indices by local authority district* (released 19 Jun 2025; output per hour 2004–2023, per job 2002–2023), with the accompanying £-level, jobs and hours tables.
- **Statistical neighbours** — ONS, *Clustering similar local authorities and statistical nearest neighbours in the UK, 2026* (released 18 Mar 2026) — the **economic** nearest-neighbour set.
- **Employment / businesses** — NOMIS: *Business Register and Employment Survey (BRES)* employee jobs by SIC (2023–2024) and *UK Business Counts* (enterprises) by SIC and size band (2025).

### Designed for the 2024 update

GVA and productivity currently run to **2023**; ONS refreshes balanced GVA (spring) and subregional productivity (summer) annually, so 2024 is expected mid-2026. BRES already runs to **2024** and UKBC to **2025**. Every chart reads its latest year from the embedded data and the narrative text is generated from it, so a new edition drops in by re-running the build — no design changes.

### Notes & caveats

- Current-price growth mixes real growth and inflation — don't read nominal GVA gains as real-terms gains.
- Regional and national GVA aggregates are summed from local-authority building blocks; CVM money values are summed on ONS's 2022 reference-year basis.
- Sector value-per-job divides ONS GVA by BRES employee jobs (Great Britain, excludes most self-employment) — read it as a cross-sector comparison, not a precise wage figure.
- The UK = 100 index is relative: a falling index can coincide with rising absolute productivity if the UK grew faster.

---

## Economy — GDHI dashboard

[`economy/gdhi.html`](economy/gdhi.html)

Interactive dashboard covering **Gross Disposable Household Income (GDHI)** for Gateshead and the North East in one product: a **Per head benchmark tab** quoting the ONS-published GDHI per head series (1997–2023) against the team's standard comparator sets, plus the small-area **explorer** across ONS's "other geographic areas" estimates, 2010–2023. (The per-head benchmarking previously lived in a separate `gdhi-per-head.html` dashboard, merged into this one in July 2026.)

### What's in it

- **3,427 areas** across 18 geography types — parliamentary constituencies, towns, travel-to-work areas, integrated care boards, health boards, MSOAs, plus derived **Local Authority District** and **ITL region** aggregates and a UK national total
- **126 Gateshead LSOAs** from the ONS small-area GDHI release, with full per-LSOA time series
- **GDHI per head** computed from ONS Mid-Year Population Estimates (NOMIS) — both **total population** and **working-age (16–64)** denominators
- **Interactive choropleth map** of all 126 Gateshead LSOAs with five colour metrics (per-head, total GDHI, growth %, population)
- **14 years** of data (2010–2023), **17 income components** per area
- **Specialty zones** from the ONS dataset — Central Activities Zone, Northern Isle of Dogs, OPDC, Clyde River Region, Clyde River Gateway, Highlands & Islands, West Midlands Metro

### Tabs

| Tab | What it shows |
|---|---|
| Gateshead | Borough headline (£3.81bn / £18,988 per head in 2023), per-head trajectory vs NE and UK, four Westminster constituencies, share-of-borough by constituency, income-component breakdown, all 27 Gateshead MSOAs, comparison with neighbouring boroughs |
| Per head benchmark | **ONS-published GDHI per head, 1997–2023** (ELS extract of the regional GDHI release): £19,127 in 2023, the £5,709 gap to the UK average, rank 329 of 361 UK LADs (bottom decile), NEMSA seven (6th of 7), all 20 ONS economic statistical neighbours (above only 1), sortable comparator scorecard, distribution histogram and a searchable 361-LAD league table — with its own Overview / Trends / NEMSA & neighbours / National league / About sub-tabs |
| LSOAs & Map | Choropleth of 126 Gateshead LSOAs — switch between per-head GDHI (total or working-age), GDHI £m, growth %, or population. Pan/zoom, hover for detail, click for trajectory. Distribution histogram + ranked league table. Inequality ratio (richest:poorest LSOA) alongside median and mean |
| North East | All NE LADs / constituencies / towns / TTWAs / MSOAs ranked and tabled, switchable by geography type and sort metric |
| UK Context | UK total, 12 ITL regions ranked, indexed growth trajectories, where Gateshead sits in the 350-LAD league table |
| Specialty Areas | CAZ, NIOD, OPDC, Clyde, Highlands & Islands, West Midlands Metro — each compared with Gateshead and the UK total on an indexed basis |
| Compare | Pick any combination of UK areas. Switch component, switch between £m / indexed-to-2010 / YoY %. Presets for Gateshead, NE big cities, NE boroughs, UK regions |
| Explore | Drill into any single area's full 17-component breakdown |

### Data sources

- **GDHI**: [ONS — GDHI estimates for other geographic areas, 2010 to 2023](https://www.ons.gov.uk/economy/regionalaccounts/grossdisposablehouseholdincome) (statistics in development, published 28 May 2026). The companion "small-area" workbook supplies LSOA-level England/Wales, Data Zone Scotland, and SOA Northern Ireland figures.
- **Population**: ONS Mid-Year Population Estimates via [NOMIS](https://www.nomisweb.co.uk/) — LAD-level by five-year age band (2010–2023) and small-area (LSOA) by single year of age (2011–2023). Three age bands (0–15, 16–64, 65+) are aggregated to compute total population for the per-head denominator; working-age GDHI per head uses the 16–64 band only.
- **Boundaries**: Gateshead LSOA boundaries (2011 census geography) from [ONS Open Geography Portal](https://geoportal.statistics.gov.uk/) — super-generalised clipped polygons for fast web rendering.

GDHI is the amount of money that all individuals in the household sector have available for spending or saving after direct and indirect taxes and direct benefits. The estimates apportion LSOA / Data Zone / SOA building blocks to wider geographies. All £-million values are **current prices**; per-head figures are £ of current-price GDHI per resident per year.

### Notes & caveats

- Current-price growth combines real growth and inflation — don't read +83% UK growth since 2010 as a real-terms gain.
- Don't sum across geography types (e.g. PCs + Towns). They overlap.
- The four Gateshead-named Westminster constituencies extend into Consett (County Durham) and Washington (Sunderland borough), so their sum (£7.33bn) overstates Gateshead borough. The proper borough figure (£3.81bn) is the LAD aggregate, derived from summing all 27 Gateshead MSOAs.
- The UK total in this dataset excludes Northern Ireland (NI uses a different geography that isn't apportioned in the same way for these "other geographic areas" tables).
- Per-head figures in the **explorer tabs** are **author's calculations** (GDHI ÷ MYPE population, as described above); the **Per head benchmark tab** quotes the ONS-published series directly (£19,127 for Gateshead in 2023 — the £18,988 differs because of the MYPE denominator construction). Where a single official per-head figure is needed (e.g. in reports), use the benchmark tab's £19,127 and label the explorer figure as derived.
- In the Per head benchmark tab, £ levels are ONS-published figures quoted directly; the UK = 100 index, growth rates, gaps, ranks and medians are author's calculations from those published values. Current prices throughout — the UK = 100 index and rank trajectory are the inflation-free reads.
- GDHI LAD values are modelled apportionments of regional totals and are revised back through the whole series at each release; 2024 data (with revisions) expected autumn 2026 — refresh the ELS extract, re-run the per-head build, and re-merge (`gdhi-per-head/merge_into_gdhi.py` in the workspace).

---

## Economy — ELS scorecard (all local indicators)

[`economy/els-scorecard.html`](economy/els-scorecard.html)

**Every indicator in the ONS Explore Local Statistics service that covers Gateshead** — 88 of the 108 ELS tables, spanning 10 domains (population, work & income, economy & productivity, business, housing, education & skills, health & wellbeing, environment & energy, connectivity & transport, amenities & culture) — benchmarked in one product against England/UK/GB, the North East, the NEMSA seven, the ONS economic statistical neighbours (2026 economic set) and the full distribution of UK local authorities.

### Tabs

| Tab | What it shows |
|---|---|
| Overview | Six headline KPIs, quartile mix by domain (Gateshead's Q1–Q4 position on 70 ranked indicators), the twelve indicators furthest above/below the national benchmark, and six generated key findings |
| Scorecard | All 88 indicators in one sortable, searchable, domain-filterable table — Gateshead vs benchmark vs North East, rank (1 = best on the indicator's stated direction) and quartile chip; click any row to open it in Explore |
| Explore | Any single indicator in depth: value with 95% CI where published, trend vs benchmark and NE, NEMSA seven bar, statistical-neighbours bar (with coverage note), national distribution histogram, source and direction statement |
| About & notes | Methodology, per-indicator source/period/coverage table, caveats, refresh plan |

### Headline findings (as built, July 2026)

- Bottom UK quartile on **11** ranked indicators, top quartile on **9**: deficits cluster in pay, household income, productivity and health; strengths in learning, connectivity and affordability.
- **Skills pipeline is a top-quartile strength** — FE achievements +53% vs England, participation, apprenticeship starts and achievements all top-quartile.
- **Employment matches England (within the CI) but the work is low-value** — GVA per hour, median pay and GDHI per head all bottom-quartile.
- **Health carries the cost**: adult and child obesity, preventable CVD mortality and healthy life expectancy all adverse.
- **Affordability (4.8× earnings vs England 7.6×) and connectivity (4G ranked 1st of 361, gigabit above England) are assets.**

### Notes & caveats

- A compendium, not a snapshot: reference periods run September 2021 to April 2026 and are labelled on every row.
- 18 context indicators (population structure, house prices, energy use, traffic, ecosystem values etc.) are shown without a better/worse direction and are not ranked.
- 25 indicators are survey estimates with 95% CIs (marked ≈) — ranks are soft; Gateshead's CI is shown in Explore.
- All values quoted directly from the ELS workbook; ranks, quartiles and benchmark comparisons are author's calculations.
- **Auto-refreshes monthly**: a GitHub Action (`.github/workflows/refresh-els-scorecard.yml`) re-downloads the workbook on the 2nd of each month, rebuilds via `build/els-scorecard/`, and commits only when the data actually changed (the workbook's own regeneration date is ignored). Run it on demand from the Actions tab (workflow_dispatch), or locally: `python build/els-scorecard/build.py`.

---

## Town Centre Activation Value Model (Business, industry and trade)

**In development.** The tool is still being developed and tested, and its figures may change between versions.

[`business-industry-trade/meanwhile-use-value-model.html`](business-industry-trade/meanwhile-use-value-model.html), with the Excel model beside it
([blank](business-industry-trade/meanwhile-use-value-model.xlsx), [worked example](business-industry-trade/meanwhile-use-value-model-worked-example.xlsx)).

Values bringing a vacant town centre unit into meanwhile use against the public money it needs. It follows the MHCLG Appraisal Guide (4th edition, February 2026) and the Green Book (2026), so GVA and jobs are reported as Gateshead indicators rather than inside the benefit-cost ratios.

- The calculator and the workbook run the same calculations. Both are tested against one reference engine: the workbook on nine cases and the calculator on eleven, 90 values each.
- Every assumption comes from an approved register. Sourced rows carry the source, edition and location, a verbatim quote where the source has one and a Treasury confidence grade; method rules and officer inputs are marked as such.
- The worked example is hypothetical and describes no real unit.
- Version 0.3 (27 November 2026) has a shorter form (13 core inputs, the rest optional with defaults), one coloured headline figure and a How This Works pop-up. It uses the Green Book discount rates revised on 28 October 2026 (3.0%, with wellbeing values uprated by 2% a year in place of the old 1.5% health rate) and the October 2026 Budget GDP deflators. The calculations are unchanged from version 0.2.

---

## Business, industry and trade — Creative Industries (CCIS)

[`business-industry-trade/creative-industries.html`](business-industry-trade/creative-industries.html)

Baseline dashboard of the **DCMS Creative Industries** across the seven local authorities of the **North East Mayoral Strategic Authority** (NEMSA). Companion to the CCIS Framework Data & Evidence consultation.

### What's in it

- Business counts, employment and Gross Value Added by creative-industry sub-sector
- Local-authority breakdowns across the seven NEMSA councils
- Sector and area filters, time-series trends, sector mix views

### Data source

**DCMS Creative Industries Sector Economic Estimates** — business counts, employment and GVA by SIC subclasses defined as "creative industries" by DCMS. The underlying business and employment counts come from the ONS Inter-Departmental Business Register (IDBR) and Business Register and Employment Survey (BRES).

---

## People, population and community — Gateshead Built-Up Areas

[`people-population-community/built-up-areas.html`](people-population-community/built-up-areas.html)

Profile of the **seven built-up areas inside Gateshead Metropolitan Borough** (Gateshead, Whickham, Blaydon, Birtley, Ryton, Crawcrook & Greenside, Rowlands Gill), benchmarked against the wider North East and all 1,395 England & Wales BUAs.

### What's in it

| Section | What it shows |
|---|---|
| Profile | One scorecard per BUA — classification chips, 2021 population, house price, employment change, inactivity, ageing |
| Map | The seven Gateshead BUAs plotted geographically. Filter by Combined classification / Income deprivation / Job density / Relative access / Coastal / Size / Visitor profile |
| Population | 2001 vs 2021 counts, % change vs national & NE averages, age-band shifts |
| House prices | 2001 / 2011 / 2021 / 2023 median trends with national & NE reference lines |
| Employment | 2015–2024 job change in counts and %, economic-inactivity composition |
| Visitor economy | Per-BUA visitor ratios, hotspot-vs-spread scatter, NE peer benchmark, national distribution, visitor profile by classification |
| Context | Gateshead vs NE region vs class group vs England & Wales totals, distribution plots, classification breakdown |
| Takeaways | Six narrative callouts on what the data says about Gateshead |

### Data source

ONS — *Understanding towns in England and Wales: investigating socioeconomic trends, May 2026*. Source workbook: `00combinedclassificationv5.xlsx`. BUA 2024 geography from Ordnance Survey, with centroids from the [ONS Open Geography Portal](https://geoportal.statistics.gov.uk/) (`main_ONS_BUA_2024_EW_V2`).

Inputs the dashboard draws on:

- 2001, 2011 & 2021 Censuses (population totals + age structure)
- Business Register and Employment Survey (BRES) 2015–2024
- HM Land Registry 2001–2023 (median house prices)
- English IMD 2025 / Welsh IMD 2025 (deprivation flags)
- 2021 Rural Urban Classification (relative access)
- O2 Motion People Counts, Nov 2024 – Nov 2025 (visitor-to-resident ratios — **research data, not official statistics**)

### Notes & caveats

- London is excluded (different BUA methodology).
- Visitor-to-resident ratios are aggregated from LSOA to BUA via an ONS lookup table. Major destinations sitting in zero-resident commercial land (notably the **MetroCentre**) don't fall inside any of the 5,000+ BUA polygons — their footfall is attributed via whichever BUA the containing LSOA is assigned to, the most plausible explanation for Whickham's anomalously high max ratio of 16.8.
- Net employment change across the seven Gateshead BUAs is **−900 jobs (2015→2024)**, despite the main Gateshead BUA gaining +5,000. The satellites collectively lost ~5,900.
- House prices use median sale prices and don't control for accommodation type.
- The map uses CARTO Light tiles and Leaflet — no API key required, but a network connection is needed for tiles. Everything else (data, charts) is embedded.

---

## People, population and community — Gateshead Deprivation (IMD 2025)

[`people-population-community/indices-of-deprivation-2025.html`](people-population-community/indices-of-deprivation-2025.html)

Ward, domain and neighbourhood breakdown of the **English Indices of Deprivation 2025 (IoD2025)** for Gateshead, built to **target social value commitments where need is deepest and reach is widest**.

### What's in it

| Tab | What it shows |
|---|---|
| Overview | Gateshead's national position (53rd most deprived of 296 LADs), the spread of its 126 neighbourhoods across national deprivation deciles, and headline indicators as real headcounts — 55,875 income-deprived residents, 14,697 children in income-deprived families, 22,498 employment-deprived, 12,466 older people |
| Domains | The seven IoD domains ranked by Gateshead's **rank among all 296 English local authorities** (the only fair cross-domain comparison), a borough radar profile, and worst-decile neighbourhood counts per domain |
| Wards | League table of all 22 wards by population-weighted IMD score, with per-ward indicator headcounts; click a ward for its domain radar and full profile |
| Map | Leaflet choropleth of the 126 LSOAs or 22 wards, colourable by 10 measures (overall IMD, income, employment, child poverty, health, crime, older-people income deprivation, education, barriers, living environment) |
| Priorities & targeting | Intensity-vs-reach priority matrix, three priority tiers, and targeting recommendations linking the borough's worst domains to the wards carrying the most need |

### Key findings

- **53rd most deprived of England's 296 local authorities** (top 18%). Worst on **Health & Disability (27th nationally)** and **Employment (35th)**; best on **Barriers to Housing & Services (273rd)** — i.e. good physical access.
- **24 of 126 neighbourhoods (19%) in England's most-deprived 10%; 45 (36%) in the worst 20%** — yet 17 sit in the least-deprived 20%. Deprivation is concentrated, not uniform.
- Five most deprived wards: **Felling, High Fell, Deckham, Saltwell, Bridges**. **Saltwell** carries the most income-deprived residents (4,539) and children in income-deprived families (1,629) — the gap between *intensity* and *reach*.
- **42% of Gateshead's children** live in income-deprived families (England 37%).

### Data sources

- **IoD2025** — Ministry of Housing, Communities & Local Government, *File 7: All ranks, scores, deciles and population denominators* (LSOA 2021 geography). [gov.uk](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025)
- **Geography** — ONS Open Geography Portal: LSOA (2021) → Ward (2024) → LAD (2024) best-fit lookup, plus 2024 ward and 2021 LSOA generalised boundaries (Gateshead's current 22 wards).

### Notes & caveats

- Ward scores are population-weighted averages of constituent LSOA scores; national domain ranks are computed against the same measure for all 296 English LADs (author's calculation from File 7). LSOA→ward assignment is best-fit, so ward edges are approximate.
- **Comparability:** IoD2025's Income and Employment domains use **Universal Credit** data, which captures a broader population than IoD2019's legacy benefits. Absolute rates are therefore higher than 2019 and **must not be read as change over time** — the Indices are designed for *relative* ranking, which is exactly how this dashboard uses them.

---

## Employment and labour market — Employer Skills Survey 2024

[`employment-labour-market/employer-skills-survey-2024.html`](employment-labour-market/employer-skills-survey-2024.html)

Dashboard of the **Department for Education Employer Skills Survey (ESS) 2024**, benchmarking the **North East** against England's nine regions on the demand for, and supply of, workforce skills.

### What's in it

| Tab | What it shows |
|---|---|
| Overview | North East headline scorecards (61,239 employers, 14% with a vacancy, 16% with a skills deficiency, 59% training, 38% apprenticeships, 11% using AI), a rank-of-9 "at a glance" strip, NE-vs-England-weighted comparison, and six generated key-finding cards |
| Skills shortages & gaps | Any-deficiency and vacancy incidence by region, the North East's skills gaps broken down by occupation (skilled trades stands out), and the SSV-vs-skills-gap explainer |
| Training & apprenticeships | Apprenticeship engagement by region (NE is **#1 in England**), training incidence by region, and the mix of training types NE employers provide |
| Future skills, AI & quals | Anticipated upskilling need by region (NE **#1 at 68%**), the drivers behind it, AI current-use vs planned-adoption (NE lowest), and T-Level awareness |
| Regional comparison | Sortable, colour-shaded matrix of all nine regions across eleven measures, with the North East highlighted and an employer-weighted England reference row |
| About | Methodology, the **no-Gateshead-data** caveat, definitions, base sizes and caveats |

### Key findings (North East)

- **Highest apprenticeship engagement in England** — 38% currently offer or have offered apprenticeships in the last three years (England ~26%); 17% currently have apprentices on site (joint-highest).
- **Highest anticipated need for upskilling in England** — 68% expect to need new skills in the next 12 months, driven by new products/services and regulation (both 48%).
- **Lowest AI adoption in England** — 11% use AI now and just 6% of non-users plan to adopt; yet NE's AI adopters are the **most committed to embedding it further** (92%, England's highest).
- **Softest labour demand but a skilled-trades pinch** — lowest vacancy incidence (14%), but the **highest skilled-trades skills gap** of any region (4%, statistically significant).
- **High talent under-utilisation** — 49% report over-qualified staff, the second-highest rate in England.

### Data source

**Department for Education — Employer Skills Survey 2024**, England regional data tables (`Employer_Skills_Survey_2024_England_regional_data_tables.xlsx`), fieldwork by IFF Research. Tables used: 1, 3, 4, 13, 117, 134, 139, 156, 159, 160, 163, 204, 222, 224, 225. All figures are embedded in the HTML; the England reference figures are computed in-browser as the employer-count-weighted mean of the nine regions.

### Notes & caveats

- **Geography.** This is the **regional** table pack — its finest geography is the nine Government Office Regions. It carries **no Gateshead, local-authority or combined-authority breakdown**; the North East region is used as the closest proxy. DfE publishes ESS **local-authority-district** estimates separately on [Explore Education Statistics](https://explore-education-statistics.service.gov.uk/find-statistics/employer-skills-survey), which can be slotted into the same dashboard structure for a true Gateshead build.
- The North East has the **smallest unweighted sample** of the nine regions (342 core interviews; ~84–93 on the apprenticeship and T-Level modules), so its figures — especially module-based ones — carry wider margins of error. Small inter-regional differences are indicative, not definitive.
- ESS surveys **establishments (sites)**, not enterprises; percentages are rounded to whole numbers before ranks and the weighted England average are computed.

---

## Briefings

Written briefings from the Economic Intelligence team sit in [`briefs/`](briefs/) (Word/Markdown, filed by date `YYYY-MM-topic`) and, from July 2026, as branded HTML documents in [`policy/`](policy/) — catalogued on the landing page like the dashboards, styled to read like a document.

| Date | Briefing | What it covers |
|---|---|---|
| August 2026 | [Policy update — 3rd edition, 10 August](policy/policy-update-2026-08.html) | Scan covering 13 July to 10 August. Fiscal devolution becomes a dated programme — business rates share from April 2027, Overnight Visitor Levy power from spring 2027, income tax share from 2028 replacing central grant, with the equalisation design undefined and the detail split between the 28 October Budget and an undated Spending Review. Local growth and devolution policy move to No10 North. A 20% business rates discount for pubs, clubs and live music venues from April 2027; VAT off domestic electricity from 1 October; the £2 bus fare cap back in January 2027. The high streets select committee inquiry closes 7 September. Replaces the [13 July edition](policy/policy-update-2026-07.html) |
| July 2026 | [Policy update — 2nd edition, 13 July](policy/policy-update-2026-07.html) | New and changed government and regional policy affecting Gateshead's economy — NGS £120m/MDZ views closing 31 July, Gateshead a named NE Pathfinder partner, new NE LSIP 2026–2029, Industrial Strategy quarterly + year one, UC structural break, TLFS slippage. Replaces the [3 July edition](briefs/2026-07-policy-update/) (retained for the record) |

---

## Adding a new dashboard

1. Identify which **ONS topic** the dashboard's primary data sits under (see [ons.gov.uk](https://www.ons.gov.uk/)).
2. Drop the HTML file into the matching folder:
   - `economy/` — regional accounts, GDP, GVA, prices, public finance
   - `business-industry-trade/` — sectors, business activity, manufacturing, retail, tourism
   - `employment-labour-market/` — jobs, earnings, skills, unemployment _(create folder when first dashboard lands)_
   - `people-population-community/` — population, housing, deprivation, health, education
3. Use **kebab-case** filenames (`some-dashboard.html`), no spaces.
4. Add a row to the catalogue table at the top of this README, and a card on [`index.html`](index.html).
5. For multi-theme dashboards, file under the **source publication's** ONS topic and tag secondary themes in the catalogue description.

## Enabling GitHub Pages

1. In the repo on github.com, go to **Settings → Pages**.
2. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**.
3. Save. After a minute or two, the catalogue will be live at `https://nadamsghc.github.io/Economic-Intelligence/`.

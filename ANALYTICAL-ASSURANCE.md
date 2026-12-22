# Analytical assurance note — ELS scorecard, GDHI, productivity and Local Outcomes Framework dashboards

**Status: experimental analytical products, not official statistics.** Built from published official statistics, but the derived measures (ranks, quartiles, indices, better/worse directions) are the author's analytical judgements. Treat with caution and verify figures against the source releases before using them to inform decisions.

This note applies the **Aqua Book (2025)** framework — proportionate quality assurance, verification vs validation, an assumptions log, and named roles — to:

- [`economy/els-scorecard.html`](economy/els-scorecard.html) — all 88 ONS Explore Local Statistics indicators covering Gateshead
- [`economy/gdhi.html`](economy/gdhi.html) — GDHI per head benchmarking, 1997–2023, and the small-area GDHI explorer, 2010–2023 (the per-head benchmarking previously sat in a separate `gdhi-per-head.html`, merged into this product in July 2026)
- [`economy/productivity.html`](economy/productivity.html) — GVA and productivity position, 1998–2023, with the statistical-neighbour scorecard and UK league table
- [`economy/gva-2024.html`](economy/gva-2024.html) - GVA position, 1998–2024, on the 23 September 2026 edition, with NEMSA and statistical-neighbour benchmarking, a league table and a revisions comparison (added 24 September 2026)
- [`economy/productivity-2024.html`](economy/productivity-2024.html) - productivity position, 2002–2024, on the 24 November 2026 edition, with NEMSA, wider North East and statistical-neighbour benchmarking, rankings, revisions and a narrative (added 24 November 2026)
- [`performance-outcomes/lgof-comparator.html`](performance-outcomes/lgof-comparator.html) — Gateshead's position on MHCLG's Local Outcomes Framework (first edition, 1 July 2026), 112 live metrics rendered as 137 series against six comparator groups (added 30 July 2026)

Last updated: 24 November 2026.

---

## 1. Purpose, use and proportionality

These are **descriptive monitoring and benchmarking products**: they answer *"where does Gateshead stand, against whom, on what definition?"* They make no causal claims, no forecasts, and no appraisal of interventions.

**Assurance tier** (Aqua Book proportionality): *dashboard / published brief* — definitions block, caveats section, manifest provenance, structured review, and (this document) an assumptions log.

**Not sufficient for:** business cases, funding bids or investment decisions. Under the **Green Book (2026)**, evidence feeding an options appraisal needs a step-up this work has not had: a named **independent assurer**, sensitivity analysis of key assumptions, optimism-bias treatment, and additionality discipline (deadweight, displacement, substitution, leakage) applied to any claimed benefits. If a figure from these dashboards is carried into a business case, re-assure it at that tier first.

## 2. Roles (Aqua Book four-role model)

| Role | Who | Notes |
|---|---|---|
| Commissioner | N. Adams (author, personal capacity) | Set the requirement: all ELS indicators, house comparator sets |
| Analyst | Claude (AI-assisted build), sessions of 7 July 2026 | Built pipeline, dashboards and this log; self-assured |
| Assurer | **Not yet independently assured** | Structured self-review performed (§4); an independent review by a colleague (or a separate structured AI-assisted review session) is recommended before high-stakes use |
| Approver | N. Adams | Publication to the repository constitutes approval of the products as *experimental* |

## 3. Assumptions log

### ELS scorecard

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| A1 | **Indicator direction (polarity)** — each of the 88 indicators is classed *higher-is-better* (+), *lower-is-better* (−) or *context* (no direction). 70 ranked, 18 context. | Author's analytical judgement, stated on every Explore page. Full classification in `build/els-scorecard/parse_all.py` (`POL`). Contentious calls documented in A2. Misclassification would invert a rank; the direction is printed beside every rank so a reader can challenge it. |
| A2 | Contentious direction calls: **amenity rates** (supermarkets, sports facilities, museums, library/rail access, cultural participation) = higher-better, as access-to-services measures; **domestic electricity & gas consumption** = context (lower use is efficiency *or* fuel poverty — ambiguous); **house prices, population size/structure/change, traffic flow, food outlets, short-term lets, active-business counts, ecosystem-service £ values** = context (level reflects size, geography or preference, not performance); **business births** = higher-better and **deaths** = lower-better (churn's dynamism value is acknowledged but net framing preferred); **net housing additions** = higher-better (supply-side framing); **child underweight** = lower-better (alongside obesity/overweight). | Where a direction is genuinely arguable the indicator was placed in *context* rather than forced. |
| A3 | **National benchmark preference**: England > UK > Great Britain > England & Wales — the first with data on the indicator's latest period. Matches each source's coverage; the chosen benchmark is named on every row. | Comparing an England-only DfE measure with a UK average would mix coverages. |
| A4 | **Rank basis**: latest period column only, among local authorities with data on it (n stated per indicator); rank = 1 + count(strictly better); quartile = ⌈4·rank/n⌉. Legacy/dissolved LAD codes drop out because they have no latest-period value. | Ties share the better rank. n varies from 132 (persistent absence) to 382 — ranks are not comparable across indicators, only within. |
| A5 | **Direction-adjusted % vs benchmark** = polarity × (Gateshead ÷ benchmark − 1). A deliberate relative scale across mixed units; it says nothing about absolute importance. | Used only for the "furthest above/below benchmark" chart; labelled as author's calculation. |
| A6 | **Survey estimates**: 25 indicators carry published 95% CIs (marked ≈). Gateshead's latest-period CI is shown; ranks on these indicators are treated as soft and differences within the CI as not meaningful. APS-based local estimates have been ONS **official statistics** since 11 August 2026, and are not accredited official statistics. | CI series (beyond latest period) not embedded — a simplification. |
| A7 | **Comparator sets**: the North East Mayoral Strategic Authority (NEMSA) seven; ONS economic statistical nearest neighbours (2026 release, economic set, similarity order). England-only sources lose the 6 Welsh/Scottish/NI neighbours — stated on each Explore page, never silently shrunk. | Sets fixed as of the 2026 releases; refresh when ONS re-clusters. |
| A8 | **Monthly series** (average house price) downsampled to one observation per year plus the latest month for the trend chart; ranks use the latest month. | Cosmetic only; no derived statistic uses the dropped months. |
| A9 | **Excluded tables** (20 of 108): no Gateshead row — NI/Wales/Scotland-specific variants, region-level FDI/R&D/exports, travel-time-to-employment, homicide (police-force areas). Population-by-age-and-sex detail summarised by the five structure indicators instead. | Listed in the dashboard's About tab. |
| A10 | **Values quoted as published** (rounded to ≤4 significant figures for embedding); no deflation applied anywhere — money values are current prices except GDP per head CVM (real, as published) and ecosystem values (2024 prices, as published). | Definitions discipline: nominal never presented as real. |
| A11 | **Reference periods differ by indicator** (Sept 2021 – Apr 2026) and are labelled on every row; the scorecard is a compendium, not a snapshot. | The single biggest misreading risk; flagged in the header caveat. |

The Business Map and its assumptions C1 to C9 were withdrawn from the site on 16 October 2026.

### GDHI per head dashboard

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| B1 | GDHI per head = ONS-published figure (current prices, residence-based, all-ages denominator), quoted directly — this is the official series behind the £19,127 (2023) figure; the companion `gdhi.html` per-head figures are derived with a different (MYPE) denominator and labelled as such. | Reconciliation note in the README. |
| B2 | **UK = 100 index** used as the inflation-free read of relative position (no LAD-level real GDHI exists); nominal growth always labelled nominal. | A falling index can coincide with rising real income — stated in the dashboard. |
| B3 | Ranks among the 361 UK LADs in the workbook (2023 boundaries), 1 = highest income; National Accounts estimates carry **no CIs but are revised through the whole back series each release** — nearby ranks treated as equivalent. | 2024 release (~autumn 2026) will revise history; rebuild, don't append. |
| B4 | Comparator sets as A7. | — |

### GDHI small-area explorer (added 28 July 2026)

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| C1 | The **LAD, ITL-region and national aggregates in the explorer are derived by the build**, not published by ONS: they sum the LSOA / Data Zone / SOA building blocks in the "other geographic areas" release. | Sums of modelled apportionments; use the per-head tab's published series for any quoted LAD figure. |
| C2 | Those derived aggregates cover **Great Britain, not the UK** — the building blocks are English and Welsh LSOAs and Scottish Data Zones, so Northern Ireland's 11 districts are absent. The national row is labelled Great Britain (2023 total £1,656,256m against an official UK £1,695,436m; the £39,180m difference is Northern Ireland). | Corrected 28 July 2026 after the July verification pass found the row labelled United Kingdom. Coverage is stated in the About tab and on the affected chart descriptions. |
| C3 | Area counts quoted in the interface are **3,425 areas, 350 GB local authorities and 11 ITL regions**, after two source header rows ingested as areas were removed from the data. | Corrected 28 July 2026 (the counts previously read 3,427 / 351 / 12, and one panel carried a stale 1,946 from an earlier build). |

### Productivity & GVA dashboard (added 28 July 2026)

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| D1 | GVA and productivity series quoted **exactly as published** by ONS — regional GVA (balanced) by industry for local authorities (April 2025 release, data to 2023) and subregional productivity by local authority district (19 June 2025 release, data to 2023). No re-derivation where an official figure exists. | Newer editions exist. ONS published local authority GVA for 2024 on 23 September 2026 and subregional productivity for 2024 on 24 November 2026, both with back-series revisions, so rebuild and do not append. |
| D2 | The **business base total is the published UKBC figure** (5,580 enterprises, 2025), not the sum of the disclosure-rounded size bands (5,575). Size-band shares are computed on the band sum, so they remain internally consistent. | Corrected 28 July 2026; the difference is disclosure rounding, not error. |
| D3 | The statistical-neighbour scorecard resolves **all 20 economic neighbours**, including Barnsley (E08000016) and Newry, Mourne and Down (N09000010), both added from source on 28 July 2026 after the July verification pass found Barnsley carried a non-existent code (E08000038) and Newry missing from the areas dictionary. | Newry's 2023 per-job and jobs values are suppressed at source; the series ends 2022 for those two measures and the table shows the last published value. |

### Productivity 2024 dashboard (added 24 November 2026)

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| P1 | Output per hour, output per job, index values, hours and jobs quoted **exactly as published** by ONS in the 24 November 2026 edition. Ranks, growth rates, medians, hours per job, revisions and the value of the gap are our calculations and are labelled as such. | These are official statistics in development. ONS says revisions are typically largest for the previous year, because of new input data. |
| P2 | **Indicative real output per hour** for local authorities divides chained volume GVA (2023 money value, complete September 2026 regional accounts) by published productivity hours. It is unsmoothed, so it carries **no headline, KPI or rank**. It appears only on the Growth tab and in the Narrative with both a 2018 and a 2019 base. | ONS does not publish real terms productivity for local authorities because the data are too volatile. Gateshead shows why: its real GVA jumped around 7% in 2019 and fell back in 2020, so its real output per hour fell around 4.4% from a 2019 base but rose around 7.1% from 2018 (UK 4.3% and 4.8%). The pre-publish check caught a headline built on the 2019 base, and it was withdrawn. The build asserts that the method, applied to the seven NEMSA councils together, tracks the published NEMSA chained volume series to within half an index point in every year (largest gap 0.38). That check is on seven councils together, so it does not test one authority's volatility. |
| P3 | **NEMSA is the published combined authority row** (E47000014, labelled "North East" by ONS), not a sum or average of councils. | The build checks the seven councils' hours add to the published NEMSA hours in every year. |
| P4 | **Ranks are out of authorities with published figures**: 295 in England and 360 in the UK (the Isles of Scilly are not published). Northern Ireland has no 2024 per job figure at local level. | Denominators are printed with every rank. |
| P5 | **No error bars**. ONS publishes no confidence intervals for these modelled estimates. | Stated on every chart note and in the caveats, with the advice not to read small differences between areas. |
| P6 | **Editions are never mixed.** The previous edition appears only on the Revisions tab. | The component approach lifted pound levels by around 10% for Gateshead in 2023, so earlier products quoting £32.16 are on the previous edition. |

### GVA 2024 dashboard (added 24 September 2026)

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| G1 | GVA and GDP per head quoted **exactly as published** by ONS in the 23 September 2026 edition (1998–2024). Growth rates, ranks, shares, revisions and GVA per employee job are our calculations and are labelled as such. | 2024 is provisional. The build reconciles the twelve North East authorities to the published North East total in every year (largest difference £3m, rounding). |
| G2 | **51 suppressed authorities are left out of every rank and distribution**, not estimated. Ranks are out of the 310 with data, and the denominator is printed with every rank. | ONS suppressed the whole series for these areas pending an ITL25 conversion fix. Seven of the twenty ONS economic neighbours are affected (Newport, Vale of Glamorgan, Denbighshire, Ceredigion, Pembrokeshire, Conwy, Somerset). Ranks will move when the complete dataset lands in four to six weeks, so rebuild then. |
| G3 | **North East, England and UK figures are the published ITL1 and country totals**, not sums of local authorities, because the suppression makes England and UK sums incomplete. UK totals and growth include Extra-Regio, as in the ONS headline. UK industry shares use the UK less Extra-Regio, on the same basis as the regions. | Caught in the narrative gate: the first build labelled the UK less Extra-Regio as the United Kingdom, overstating UK real growth since 2019 (5.2% against 4.5%). |
| G4 | **GVA per employee job** divides current price GVA by BRES employee jobs for the same year (2024), for industries with at least 500 Gateshead employee jobs. Real estate is excluded because its GVA includes imputed rent. | BRES excludes most self-employment and is rounded, so levels are an approximation, labelled so on the chart. |
| G5 | **Revisions compare editions on their own terms**, current price levels directly and real growth within each edition's own chained volume series (2022 prices in the previous edition, 2023 prices in this one). | Chained volume levels from different price bases are never compared. |
| G6 | Real terms movements in **public administration, health and education** are flagged as saying little about local performance, because ONS allocates them to local authorities using BRES employment. | Stated in the caveats. It explains the large real fall in health GVA (2014–2024) while cash GVA rose. |

### Local Outcomes Framework comparator (added 30 July 2026)

MHCLG publishes no dataset behind the framework and its digital tool is not live, so every metric
is assembled from the original publication the framework names. The registry
(`pipelines/lgof-comparator/src/registry.py`) is the single source of truth for polarity, units,
verdict suppression and every note the product displays.

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| L1 | **Comparison universe includes Gateshead in every group.** MHCLG's fifteen statistical neighbours and the ONS economic twenty are defined as Gateshead's *neighbours* and exclude it; Gateshead is added to both, making 16 and 21, so the median and the rank are computed on the same authorities. | Reporting a rank against one universe and a median against another is not defensible in a footnote. The addition is stated on the group control and in the About tab. It moves a 15-member median slightly. |
| L2 | **Better/similar/worse is a confidence-interval test against the group median** — better or worse where Gateshead's published 95% interval excludes the median, similar where it includes it. This is OHID's own Fingertips convention. Available on 49 of 137 series. | Not a formal test of difference between two estimates: the median is treated as a fixed benchmark, which is how Fingertips treats England. It understates uncertainty because the median itself is estimated. |
| L3 | **Where no interval is published, only position is shown** — rank of N and quintile band, explicitly labelled position and not significance, on 64 series. | Administrative returns have no sampling error but do have recording differences between authorities, which a rank cannot see. Stated on every such metric. |
| L4 | **Quintile bands are not computed below 10 authorities with a value.** The NEMSA seven would put 1.4 authorities in a band. The rank is still given for every group. | A band on a group of seven would read as precision that is not there. |
| L5 | **Group medians are not computed below 3 authorities with a value** in the period; the trend line drops those periods rather than drawing a median of two. | |
| L6 | **11 metrics carry `no_verdict` from the registry** — tiny counts (rough sleeping, families in B&B), banded denominators (building remediation), mismatched geography (both bus metrics), raw counts not adjusted for population (domestic abuse referrals), a comparator universe too partial to rank against (local sites in positive conservation management), and estimates too imprecise to rank (18–24 employment, ±16pp). **The rank is withheld along with the verdict**, because on these metrics a rank is the thing that would mislead, not merely the significance test; their notes say so in terms. Neutral-polarity metrics are treated differently — the position is meaningful and only the direction is not, so those show "Nth highest of N" without a judgement. | Author's judgement per metric, with the reason printed on the metric. Withholding a rank loses information; giving a misleading one loses trust. The first build printed the rank beside a "not judged" badge on all 18 such series, contradicting the notes on the same page; caught in browser QA. |
| L7 | **7 metrics have no agreed better direction** and render neutral, uncoloured, with position shown and no judgement: the looked-after rate, the placement-type mix, early-help spend share, two adult social care volume measures, business deaths and the fly-tipping enforcement ratio. | Where a direction is genuinely arguable it is not forced. |
| L8 | **Metrics published only as parts are shown as parts.** 11 metrics are rendered as one series per component with no arithmetic between them — placement types, care leavers by age, road condition by class, the two adult social care volume measures, the sex-split life expectancy measures, the 18–24 pair, and the four substance-misuse series. Components carry their own vintage where they differ. | Combining them would publish a total the source does not. The substance-misuse set spans 2014/15 to 2022/23 and is explicitly not a snapshot. |
| L9 | **Unmet need (outcomes 4 and 8) is not published on any free, keyless source and is not estimated.** Four published components ship side by side with no arithmetic between them. | Subtracting all drug clients from opiate-and-crack prevalence would count non-opiate clients as meeting opiate and crack need and would mix a 15–64 base with an 18-plus one — a plausible-looking wrong number, which is worse than an honest gap. |
| L10 | **Derived metrics are labelled as the author's calculation** on the metric and in the scorecard, with the derivation and what the source *does* publish stated. Where the source publishes the figure directly — the killed-or-seriously-injured rate, the bus mileage change — that is said too. | 11 metrics are derived. The temporary accommodation rate takes both its numerator (households in temporary accommodation with children) and its denominator (households in the area) from MHCLG's own table TA1, so only the division is ours; an earlier version summed four TA2 columns over a Census 2021 count and was wrong on both. |
| L11 | **Two metrics ship as the nearest available published measure**, flagged on the metric: active travel (DfT publishes "at least once a month", not "at least twice in 28 days") and assessments not leading to support (DHSC counts requests for support, not assessments). Both are upper bounds on the metric as worded. | The cohort is right in both cases; the event is not. |
| L12 | **A share built from incomplete published parts is never ranked as if complete.** Where a component is suppressed, the authority's value is computed from the published parts, flagged `partial`, and Gateshead's own verdict is withheld when its value is partial; where comparators are partial the group carries a stated caveat. | Affects one metric (special guardianship / family networks), where 55 of 126 comparator values are partial and therefore understated, flattering Gateshead's rank. |
| L13 | **Units are registered per metric, never inferred from the title.** The framework's wording is unreliable: three business metrics titled "number of" are published as percentages, and two adult social care metrics titled "number of people" are published as rates per 100,000. | Title inference was tested and got a dozen metrics wrong. The build stops on a metric with no registered unit. |
| L14 | **Staleness is self-calibrating**, measured against each series' own observed publication cadence plus a grace allowance, not a flat rule — these metrics run from monthly returns to three-year pooled mortality rates. An `inherent_lag_months` allowance is set only where the measure's *design* explains the gap (three-year business survival names a birth cohort), and a cadence override only where the publisher issues one edition at a time (the Indices of Deprivation). | Set per metric in the registry. A wrong override would hide a genuine publication delay; both are used sparingly and listed in the registry. |
| L15 | **Periods are never reformatted**, except where a published label would misstate the vintage — DfT writes `2025` for the year ending March 2025, converted to `2024/25` with the conversion stated in the fetcher. | Otherwise the sweep reads DfT data as nine months fresher than it is. |
| L16 | **Retired GSS codes are mapped** for pure recodes only (Barnsley, Sheffield, Gateshead, Northumberland). Mergers and reorganisations are deliberately absent from the shared map because they are not one-to-one; Defra's use of the abolished Buckinghamshire county code is remapped inside that fetcher only, on rows Defra itself labels unitary. **Corrected 22 December 2026:** the NOMIS pull asked only for the live codes, which NOMIS does not serve, so Barnsley and Sheffield were missing from the five APS and ASHE series. Both code forms are now requested and the pull stops if an authority is absent. | Unmapped, two of the 132 authorities drop out silently and every group median is computed on the wrong universe. |
| L17 | **Single-period metrics show no trend** rather than a one-point line: the three Indices of Deprivation measures, the connectivity score, EPC, both DHSC volume measures and Skills for Care. IoD2019 is not stitched on, because MHCLG states IoD2025 is not directly comparable with earlier editions. | Stitching would manufacture a trend the publisher says is not there. |
| L18 | **Values are rounded to four decimal places for embedding**, far beyond any precision displayed; the unrounded figures remain in the pipeline's source stores. | |
| L19 | **A tied rank is reported as a block, and a tied block that straddles more than one fifth gets no quintile band.** Competition ranking alone (ties taking the block's best position) is withheld in favour of "joint Nth–Mth of N", and `_band` refuses to name a fifth the block does not sit wholly inside. | Found in verification. Gateshead collects no food waste separately — the joint-lowest figure in England, shared with 73 authorities — and the block's best position put it 59th of 132 and in the **middle fifth** of a distribution it is at the bottom of. Two further series moved a full band on the same mechanism. |
| L20 | **Fingertips category rows are excluded wherever a Fingertips series is read.** Three of the four substance-misuse components are published broken down by deprivation decile against the England area code; keeping those rows left 82 England rows per indicator and the last one written won. | Found in verification. England's adults-in-drug-treatment rate displayed as 2.80 per 1,000 — the least-deprived decile — where the published England figure is 4.48, on six displayed series. Local authority values, medians, ranks and verdicts were not affected. The reader is now shown the published England figure. |
| L21 | **Five ASCOF measures carry DHSC's "official statistics in development" designation** for 2024/25, being newly derived from client level data, with DHSC's own warning that low figures in some authorities reflect data quality rather than practice. | 2A, 2B/2C, 2D(1), 2E(2a)/(2b) and 3D(2a). Previously only 2A said so, while 2E and 2B/2C carried the two most negative readings on the page. |
| L22 | **ASCOF 2E is flagged as unsafe to read as a Gateshead outcome.** Cross-checked against DHSC's adult social care activity return for the same year and the same client level source, 54.4% of Gateshead's 65-and-over long-term support clients receive a community service type against the 41.2% this measure reports as living at home or with family — a 13.2 point gap where England's is 0.9 and the median across 152 authorities is 1.1, placing Gateshead at about the 94th percentile of divergence. | Consistent with an accommodation-status recording gap in Gateshead's first client level return rather than a real difference in support, and it accounts for roughly two thirds of the apparent gap to England. Stated on the metric. |
| L23 | **Children in low income families: the choice of housing-costs basis moves the comparison, not only the level**, and is stated with its positional effect. Before housing costs puts Gateshead 88th of 130 and in the fourth fifth; after housing costs, 63rd and the middle fifth. Three published caveats now travel with it: under-16s only, latest year provisional, and a mid-2024 population denominator DWP itself flags. | The earlier note claimed before-housing-costs was "DWP's own headline local series", which is not supported — the publication and the Child Poverty Strategy both lead on after housing costs. It is the longer series, which is the actual reason for the choice. |

### NOMIS Quick Look (added 28 August 2026)

A reference-lookup product, not an analytical one: it re-presents published NOMIS figures for Gateshead and derives nothing. Proportionality is therefore set at the lowest tier — the risk it carries is a *stale or mislabelled figure being quoted onward*, not a wrong inference, and the assurance is aimed squarely at that.

- **Snapshot, not a live feed.** The data is embedded and was pulled on 28 August 2026. This is a deliberate departure from the alternative of live in-browser querying, which was tested and works (NOMIS returns `Access-Control-Allow-Origin: *`), but would have made the product the only one in the repo that breaks when its source is unavailable. The mitigation for staleness is that the build records, for every dataset, the newest period NOMIS holds at build time — read from each dataset's own `time.def.sdmx.json` — and the page states on each figure whether the snapshot is that vintage. A monthly calendar sweep re-runs the pull.
- **No analysis is performed.** Every figure is as published by ONS through NOMIS and is never re-derived. The only arithmetic the product does is to add up a breakdown's own rows, which is displayed alongside the published total rather than substituted for it, and a share-of-rows percentage whose denominator is labelled “% of these rows” — never presented as a share of the published total, which would be wrong wherever disclosure rounding makes the two differ. The page says so on its face rather than claiming nothing is calculated.
- **Rounding gaps are stated, never smoothed.** Where a breakdown's rows do not sum to the published total, the note gives both numbers and the size of the gap, and tells the reader to quote one or the other but not both in one sentence. This applies to BRES sections (93,130 against 95,000 for 2024), the claimant count by age (5,030 against 5,035 for July 2026) and UK Business Counts by legal status (5,575 against 5,580 for 2025). The sentence is generated from the actual figures, so it cannot fall out of step with them.
- **Basis is named where two exist.** UK Business Counts (`NM_142_1`, enterprises) is used and named as such, with the ONS Business Demography alternative and the local-units sibling (`NM_141_1`) declared on the face of the product. BRES is shown on the employees basis with the wider employment basis displayed beside it and the difference explained.
- **Where an interval is published it is drawn; where none is published none is drawn, and the product says which is which.** Of the six datasets only the Annual Population Survey publishes a confidence interval, and every APS estimate is shown with its own — see the next bullet. For the five count datasets the absence is an absence of published uncertainty, not of uncertainty: the claimant count, UK Business Counts and the mid-year population estimate are administrative, register-based or demographic counts with no sampling error to report; BRES is a survey whose NOMIS open-access release carries no interval at local authority level; and jobs density inherits survey error through BRES and through APS self-employment. The page states this rather than leaving the absence unexplained, and the sentence is generated from the registry, so adding a survey dataset rewrites it rather than leaving a stale claim.
- **Confidence intervals are drawn, not merely stored (added 28 August 2026 with the Annual Population Survey).** APS is the first survey dataset in this product and the first to publish an interval. Every APS estimate is shown with its 95% interval in five places: under the figure on the card, as its own column in the table, as error bars on the charts, as a shaded band on the time series, and inside the copied citation. The registry's `has_ci` flag drives this, and the gate fails the build if a dataset declares an interval that no chart carries. Where ONS suppresses the interval on an individual estimate it judges too small to be reliable - the RQF1 share, 1.7% for Jan 2025-Dec 2025 - that estimate is drawn without an error bar and the panel note states how many such estimates it contains.
- **A panel may carry an older period than its dataset headline.** APS qualifications are published only on the January-December period, so `date=latest` returns a rolling quarter with every cell empty, and which offset holds the populated period rotates each quarter. The pull asks for a five-period window and the build takes the most recent period that actually has data; the panel then shows its own period on its face as an amber chip, and its citations carry that period rather than the headline's. This is deliberate: the alternative was either a blank panel or a figure silently labelled with a date it does not have.
- **A breakdown row may be a measure in its own right, not a slice of one.** The count datasets split a published total into categories, so a row cites as "<measure>, <category>". APS rows are separate survey variables, so citing them that way produced "Gateshead's employment rate ..., Economic activity rate - aged 16-64, ... is 77.6%", which is self-contradictory. Breakdowns now declare which of the two they are, and APS rows cite under their own variable name qualified by the source.
- **Gateshead only.** No comparators and no ward breakdowns, by design: comparison belongs in the analytical products where a difference can be significance-tested rather than merely displayed.

### Town Centre Activation Value Model (added 23 October 2026)

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| M1 | **Welfare ratios, GVA outside.** Benefit-cost ratios use welfare values only (value of the space, volunteering, regular participation, employment wellbeing, avoided costs, offsetting transfers) over net public cost, for Gateshead and the UK. GVA and jobs are Gateshead and NEMSA indicators. | Green Book 2026 6.41 and 8.41; MHCLG Appraisal Guide chapter 6. The ratios are therefore often low for small, short schemes; the page says so up front. |
| M2 | **Confidence grades applied literally** from the HM Treasury local partnerships guidance (Tables 7.A and 7.B): evidence over five years old is grade 6, which cuts that benefit by 40%. | Decided with the commissioner on 23 October 2026. Most guidance-mandated sources (Employment Density Guide 2015, Additionality Guide 2014) are over five years old. |
| M3 | **Scenarios, not intervals.** Low and high take the pessimistic and optimistic end of every ranged assumption; a stream whose range exceeds four times its central value is left out of the ratio (MHCLG 5.92, applied to every stream as our extension). | The whiskers on the chart are labelled as scenario ranges, not confidence intervals. |
| M4 | **Discount rate 3.0%** (Green Book discounting guidance, October 2026, 3.8), editable in Settings. Wellbeing values are uprated by 2% a year before discounting, in place of the withdrawn 1.5% health rate (Green Book 8.58, applied to WELLBYs as our extension). | Revised Green Book of 28 October 2026; version 0.2 rebuilt on it on 27 November 2026. Over five years or less the wellbeing choice moves the ratio only in the fourth decimal place. |
| M5 | **A let anyway is netted off every benefit.** With a break clause the meanwhile use ends if a commercial tenant appears. Without one it blocks the let, and the model assumes the blocked tenant would have brought similar jobs and visitors and counts the rates it would have paid as lost public income with no offsetting private gain. Costs are not reduced. | Cautious on benefits and costs. Optimism bias is not applied to a disbenefit (a negative value of the space when no break clause blocks a market let). |
| M6 | **Market rent from the unit's own rateable value**, entered by the officer from the free VOA per-property service, not from the bulk rating list. | The bulk list has a restricted licence. Rateable value is the open market rent at 1 April 2024; it is uprated with the GDP deflator, not a rent index. |
| M7 | **One coloured headline figure (version 0.3).** The £ of social value back per £1 of net public cost shows in green (£2 or more), amber (£1 to £2) or red (under £1), following the MHCLG value for money bands (3.55) without their names; a net saving shows green. A key beside it names the bands so meaning is not carried by colour alone. | Requested by the commissioner on 27 November 2026 to make the result obvious. The 13 core inputs were chosen by a one-at-a-time test on the worked example and by what the jobs and output indicators need; listed status and rates relief move the figure but stay optional with defaults, to keep keying short. The colour is judged on the figure shown, rounded to the penny. Calculations unchanged from version 0.2, and the web calculator matched the reference engine on all eleven cases after the change. |

### Productivity model and economic forecasts (added 17 December 2026)

Both are run on the data held at the 1 December 2026 freeze of the December 2026 Local Economic Assessment, and both pages and technical notes are generated from those runs.

| # | Assumption / judgement | Basis and risk |
|---|---|---|
| R1 | **Associations, not causes.** The productivity model compares 290 English councils (GVA per hour, 2024) on seven characteristics fixed before any result was seen, with industry mix added in a second model. | Every page carries a "read this first" warning. The within-council panel (2019 to 2024) is shown beside every between-council result, and most effects shrink there. |
| R2 | **Spatial standard errors** (Conley, 50 km) in the between-council models, because neighbouring councils share labour markets. | Moran's I on the residuals is reported; the checks at 100 km and 200 km are in the technical note. The within-council panel uses standard errors clustered by council. |
| R3 | **Survey characteristics carry sampling error**, which pulls their coefficients towards zero. Long-term sickness is from Census 2021, during the pandemic, and enters between councils only. | Stated in the technical note's limitations. |
| F1 | **Forecasts model the gap to England**, which follows the average of the OBR's October 2026 forecast and the median independent forecast in HM Treasury's Forecasts for the UK economy, November 2026 (its independent average for the medium term, where no median is published), where both publish one; pay and the employment rate follow the OBR alone, and the claimant rate follows the OBR's quarterly unemployment path. England is assumed to grow as the UK does. | The national path check prints Gateshead's last forecast year under each path alone. |
| F2 | **A simple rule ships wherever the model did not beat it** in the replay of history against the national forecasts published at the time. | The method comparison tab shows which ships and why. |
| F3 | **Bands come from past misses** at each step ahead (50%, 80% and 95%), widened only, never narrowed, if the 80% band held less than 70% of the time in the replay. | The number of misses behind each band is printed, because few misses make the band itself uncertain. |

## 4. Verification and validation record

**Verification (built right):**

- Parse totals reconciled against the workbook: 108 tables read, 88 with Gateshead data, LAD counts per table checked against expected geography counts (361 UK LADs; 296 England).
- Spot checks against independently known official figures: GDHI per head £19,127 (2023); employment rate 76.3% with CI 72.0–80.6 (matches the known ±4.3pp APS interval); GVA per hour £32.16 (matches the productivity dashboard's source); average house price vs UK HPI.
- GDHI dashboard figures cross-checked against the standalone GDHI extract parsed independently earlier the same day (identical values).
- Pipeline no-change gate tested: consecutive runs on the same workbook produce no diff (and a key-type comparison bug found and fixed in that test); the first live GitHub Action run correctly took the no-commit path.
- Browser QA: zero console errors; all charts render; table sorting, search, domain filter, row-click navigation and CI display verified against computed values; mobile layout checked.

**Verification — Local Outcomes Framework comparator (30 July 2026):**

- Registry binds 115 entries to 115 parsed framework metrics, zero unregistered, zero errors; a reworded metric fails the build rather than dropping silently.
- Every fetcher re-runs clean from cache; each asserts its source's layout, and several declare an expected England value before reading by position.
- Group statistics reproduced independently in a second implementation: all 137 series × 6 groups checked, and every stored median, rank and verdict recomputed from the embedded cross-section and matched.
- Verdicts re-derived from each series' own interval and the group median: all 39 agree with the stored value.
- Spot checks against independently known figures: EPC band C or above 51.07%; killed or seriously injured 48.56 per billion vehicle miles (2025 edition, which the live URL resolver found had superseded the pinned 2024 file); ASCOF 2E 65+ 41.2% against England 60.3%; RQF Level 4+ 36.6% (30.3–42.9), Jan–Dec 2021, its true vintage.
- **Two defects found and fixed during the build.** The households-with-children-in-temporary-accommodation rate used NOMIS `NM_2026_1` as its denominator, which is *TS006 Population density*, not TS041 Number of Households: Gateshead read 1,378 households against the published 88,999, inflating the rate roughly 67-fold and giving a national median of 104 per 1,000 households — a tenth of every household in England. Corrected to `NM_2059_1`, with an assertion that England's total equals the published 23,436,085 before the denominator is used, and a completeness check that then caught NOMIS filing Census 2021 under retired codes for Barnsley and Sheffield and having no rows at all for the four authorities created in April 2023. Separately, the ASCOF fetcher was reading the authority-level time series to date each measure and then discarding it, leaving nine measures with no trend.
- Narrative gate: every static sentence containing a number is generated in the browser from the embedded data, and the headline counts, the strongest/weakest finding and the currency panel were recomputed in Python from the same file and matched.
- Browser QA: zero console errors; all 137 series rendered across all 6 comparator groups and all 16 outcomes (822 renders) without an exception; confidence whiskers, median reference line, trend panel, group switching and row-click navigation verified.
- Every source landing page fetched at publish and returning 200, except Arts Council England, which returns 403 to any programmatic request including for its own front page.

**Second verification pass — independent review, 30 July 2026.** A structured adversarial review of the derived metrics, the group-statistics code and the framing was run before publication. It returned three findings that would have put a wrong reading in front of a reader, all fixed and re-verified above (L19, L20, and ranks displayed on the 18 series the product itself says must not be ranked), plus the source and caveat corrections at L21–L23 and the temporary accommodation numerator at L10. Two of its findings were checked and confirmed against the source workbooks before acting: MHCLG's table TA1 does publish both the with-children count and a household denominator by authority, and the before/after housing costs rank swing is 88th to 63rd of 130. One brief-compliance gap was accepted and closed: the commissioned analytical read on the economic and place outcomes (12 to 16) was absent and has been added, generated from the data.

**Validation (right thing built):** the products answer the commissioned question — Gateshead's standing on all available ELS indicators against the house comparator sets — and explicitly do not answer causal ("why"), predictive ("what next") or appraisal ("what should we fund") questions. Findings sentences are generated from the data, so they cannot drift from the figures they describe.

**Reproducibility (through-life QA):** source workbooks, tidy extracts and `manifest.json` provenance records; the full pipeline is in `build/els-scorecard/` and re-runs monthly via GitHub Action, committing only on real data changes; every number visible in prose is computed from the embedded data object at load.

**Verification — NOMIS Quick Look (28 August 2026):**

- Every dimension code was resolved against the live NOMIS codelists before use rather than carried over from earlier work. Two carried-over facts were checked and held: the SIC section codes `150994945`–`150994965` are absent from `industry.def.sdmx.json` (which returns 5-digit SIC classes only) but valid in data queries against both `NM_189_1` and `NM_142_1`; and `NM_57_1` publishes only items 1 and 3, not the item 2 implied by an earlier query.
- An independent gate (`pipelines/nomis-quick-look/verify.py`, 909 checks) reads the data object back out of the built HTML and reconciles it against the raw CSVs in `data/` and against the registry, using its own parsing rather than the build's — so a reduction bug surfaces as a mismatch instead of agreeing with itself. It ties every headline figure to its source row **by label** rather than by value (matching by value is circular, and cannot see two figures swapped between labels); pairs every breakdown label to its value rather than comparing sets of values (which cannot see labels rotated against values); checks every series point; checks that each pull's period equals the stated vintage and that every CSV and every query is for Gateshead E08000037; that every figure carries a period and the exact measure the registry declares; that every pull has a manifest entry with a NOMIS URL and no leaked API key; that no dataset claims no confidence interval without saying that none is published; and, against the live API, that each dataset's newest available period really is what the page says and that every source link resolves to the dataset named in the citation. `verify.py --offline` skips the two live checks.
- **The gate is itself tested.** `pipelines/nomis-quick-look/mutation_test.py` plants 21 known defects in a copy of the built page and asserts the gate fails on every one: 15 in the embedded data object (a relabelled vintage, swapped headline figures, labels rotated against values, a replaced measure definition, dead source links, a stale dataset flagged current, a hand-wave uncertainty note, the geography relabelled, an altered row value, and five specific to intervals) and 6 in the page's own rendering code (error bars at half the published interval, an upper whisker drawn at the estimate, an interval printed half as wide, a collapsed series band, the suppressed-interval guard removed, and a hardcoded dataset count). It catches 21 of 21. The history is in the verification record below and is the reason the harness is written the way it is.
- **One defect found and fixed by that gate.** The claimant count by age panel asserted in prose that its bands "sum to the 16+ total". They sum to 5,030 against a published 5,035 — ONS rounds each band to the nearest 5. The fix was structural rather than editorial: the note is now generated from the actual arithmetic for every breakdown that partitions a whole, stating either that the rows sum exactly or by how much they fall short and why, and the gate now fails any panel whose prose *promises* a sum instead of stating one. The same mechanism replaced the hand-written BRES section-sum caveat. Adding the "age unknown" category, checked at the same time, was not the explanation — it is zero for July 2026.
- **Independent verification pass, 28 August 2026.** A structured fact-check was run before publication and returned two defects that block shipping, both fixed and re-verified. First, the claimant count was described as being on the *Alternative Claimant Count basis*. It is not: `NM_162_1` is the ONS Claimant Count (NOMIS mnemonic `ucjsa`, Universal Credit and Jobseeker's Allowance claimants), while the Alternative Claimant Count is a discontinued DWP experimental series whose final release covered January 2013 to August 2022 — so a July 2026 figure was being attached to a basis that has no July 2026. Because `full_measure` is pasted verbatim into every citation the tab produces, the error would have travelled into any document quoting from it. Second, three of the five source links were wrong: `/datasets/cc` returns 404 (correct is `/datasets/ucjsa`), `/datasets/newbrespub` is the registration-gated BRES rather than the open-access dataset actually used (`/datasets/newbres6pub`), and `/datasets/pestsyoala` is the single-year-of-age population dataset rather than the five-year-band one used here (`/datasets/pestnew`). All five links are now checked against the live site by the gate on every run.
- The same pass found, and this note records, six further corrections now made: the page claimed *nothing here is calculated* while computing row sums and shares; it claimed to *work offline* while loading Chart.js and its typeface from CDNs; jobs density was described as having no sampling error when total jobs is built partly from BRES and the Annual Population Survey; the claimant count caveat overstated `NM_11_1`'s limits (it reaches regions, not only countries); no caveat said the claimant count is revised every month, which matters for a product built for onward quotation; and long SIC section names were truncated with an ellipsis in the citation string as well as on the chart axis.
- **A reproducibility gap in jobs density is now stated on the product.** The published 2024 density of 0.82 cannot be derived from the two figures the page itself shows: 104,000 total jobs over the mid-2024 population aged 16-64 of 124,790 is 0.833. Checked across the series, 2019 to 2023 reproduce to two decimal places and 2024 does not, so ONS's denominator for the latest year is not the latest mid-year estimate. The page now says so and tells the reader to quote the published density. Relatedly, the series' 2021 peak of 0.85 is denominator-driven — total jobs that year (103,000) were below 2019 (104,000) while the working-age population hit its series low on the census-rebased estimates — and the chart carries a note that its axis is truncated and that movement can come from either side of the ratio.
- The BRES employment-status breakdown was drawn as four comparable bars when the four values are nested and alternative bases (full-time and part-time are components of employees; employment is a superset). The chart has been removed; the table and its note carry the relationship without inviting the wrong read.
- Two further checks were made against the raw data rather than assumed: BRES full-time (66,000) plus part-time (29,000) does equal the employees total (95,000) for 2024, as that panel's note claims; and the three broad population age bands sum exactly to 202,509 for mid-2025.
- Browser QA: zero console messages; all 7 tabs render; charts instantiate and resize correctly on tab switch (charts built in hidden panes size to zero until their tab is shown, which the tab handler resolves); every click-to-copy table row and copy button produces the house citation format verbatim, with the full category label — chart axes truncate long SIC section names for legibility, the citation never does; the per-tab query panel reproduces each pull's full parameter set and its URL as run.
- No runtime data fetch: the built page's only external requests are the Google Fonts stylesheet and the Chart.js CDN script. `nomisweb.co.uk` appears in the file only as source hyperlinks and reproducible query URLs, never as a request the page makes.

**Verification - Annual Population Survey addition (28 August 2026):**

- Every APS variable code was resolved against the live codelist before use: 45 employment rate 16-64, 84 unemployment rate 16-64, 111 economic inactivity, 18 economic activity, 54/63 employment rate by sex, and 1902/1911/1920/1929/1938/1947 for the RQF levels. The six RQF shares sum to exactly 100.0% for Jan 2025-Dec 2025, and activity (77.6%) plus inactivity (22.4%) sum to exactly 100.0% for Apr 2025-Mar 2026.
- The denominators were checked rather than assumed, and they differ: the employment and inactivity rates use the resident population aged 16-64 (128,300), while the unemployment rate uses the economically active (99,500). The three are therefore not a partition and are not presented as one - the activity/inactivity pair is the panel that partitions, and the unemployment rate's own measure text says what its base is.
- A NOMIS labelling trap was found and handled: the variable name "Unemployment rate - aged 16-64 " carries a trailing space, which would otherwise pair an estimate with a differently-keyed interval. All labels are stripped before pairing.
- **One defect found and fixed before publication.** Breakdown rows cited as a subdivision of the dataset's headline measure, which is right for the count datasets but wrong for APS, where each row is a distinct survey variable. The citation read "Gateshead's employment rate for residents aged 16-64 (...), Economic activity rate - aged 16-64, for Apr 2025-Mar 2026 is 77.6%". Breakdowns now declare a citation mode; APS rows cite under their own variable name.
- The gate was extended from 439 to 909 checks: it re-derives the value/interval pairing from the measures column independently of the build, checks every interval against the raw CSV, requires the interval measure (21003) on every query of a survey dataset, requires every survey headline to carry an interval, checks the suppressed-interval count against the rows and that the panel note states it, checks each panel against its own period rather than the dataset vintage, and confirms the page actually contains the error-bar plugin, attaches it, and shades the series band. It also now checks `catalog.json` against the data, since that prose is hand-written and nothing else verified it - a check that immediately caught a wrong interval bound (6.6 minus 2.7 written as 4.0 rather than 3.9) in the description.
- The panel-to-pull mapping was replaced: the build now records which pull each panel came from, rather than the gate inferring it from the panel's name. The old inference silently failed to map the two new APS panels, and the guard added earlier caught that rather than skipping them.
- `mutation_test.py` was extended from 10 planted defects to 15, adding five specific to intervals: a survey estimate stripped of its interval, an interval widened without changing the source, a suppressed interval dropped from the panel note, series intervals removed so no band is drawn, and a panel relabelled with a vintage it does not have.
- **The mutation harness was found to be broken and its earlier results void.** It wrote each mutant to a path the gate never read, so the gate crashed on a missing file and the harness counted the non-zero exit as a catch. Rebuilt: the mutant path is passed to the gate explicitly with `--built`, a control run on the unmutated copy must pass before any result counts, and a crash is reported as a crash rather than a catch. Re-run on that footing the gate caught **13 of 15**. One escape was a real gap - a panel fed by a `latest_with_data` pull could be relabelled with the headline's vintage and nothing noticed, because the gate checked only that such a pull returned some period, never that the panel was labelled with the period the build actually chose. The gate now re-derives that choice and requires the panel to match it. The other was a harness artefact: the source-link check runs only against the live API, and the suite was running offline; those mutations are now tagged to run online. The gate now catches 15 of 15, on a harness whose control run passes.
- Browser QA: 8 tabs, 16 charts, all 16 instantiating and resizing on tab switch; zero console messages from the page. The error bars were verified by sampling the rendered canvas rather than by inspecting configuration - the qualifications chart paints 177 whisker pixels and 26,027 bar pixels, and the employment-rate series paints 250 pixels of interval band, after an ordinary tab click.

**Second verification pass on the APS addition (28 August 2026).** An independent
fact-check re-pulled every APS figure and interval from NOMIS and reproduced all 20
estimates and all 19 published intervals exactly, resolved all twelve variable codes
against the live codelist, and confirmed both denominators at source (employment,
inactivity and activity on 128,300; unemployment on 99,500, with 92,900 + 6,600 =
99,500 and 99,500 + 28,800 = 128,300 exactly). It returned ten findings, all now
addressed:

- **The Overview panel said "Five NOMIS datasets" against six present**, contradicted by
  the header chip beside it. The count is now generated from the data, and a planted
  mutation covers it.
- **The gate had no coverage of the rendering code at all.** Its interval checks were
  string matches for the *presence* of an error-bar plugin, not assertions about what it
  computes; six planted rendering defects - including whiskers drawn at half the
  published interval - all went undetected. The checks now pin the actual arithmetic
  expressions, the mutation suite carries those six defects permanently, and the gate
  catches all six. These remain string assertions and cannot see a semantically
  equivalent but wrong rewrite; that layer is covered by the browser QA below, and this
  note says so rather than implying the gate proves it.
- **The sample-boost caveat asserted a cause the source does not support.** It said the
  APS sample boost has been cut, explaining Gateshead's wider intervals. The APS QMI
  documents only the *Scottish* boost being discontinued (Quarter 4 2025, Scottish
  Government funding); it records no cut to the English boost covering Gateshead, and
  attributes volatility to smaller achieved sample sizes generally. The ONS letter of 11
  August 2026 does name "reductions in the sample boost and interviewer numbers" but in
  generic terms. The caveat now states the measured widening (95% half-width 2.7-3.1
  percentage points to 2019, 3.7-4.4 from 2022, re-derived across 48 periods), quotes the
  ONS volatility warning, cites the letter, and attributes a boost discontinuation only
  to Scotland.
- **A suppressed interval travelled as a bare number when copied.** RQF1, the one
  estimate ONS judges too unreliable to interval, produced a citation with nothing
  attached. It now carries "no confidence interval published for this estimate".
- The assurance bullet leading "No confidence intervals are drawn because none are
  published" was false of the product once APS landed, and is rescoped above.
- The schedule item still said the gate was 166 checks and named "the only monthly series
  of the five"; both refreshed.
- The APS time series is drawn on a truncated axis and its warning was gated on the
  series *unit* rather than on the truncation, so it did not appear. The warning now
  follows the truncation.
- A dead line in `rows_of` would have raised a TypeError had a interval-bearing dataset
  ever used a pull with no category column; removed.
- `pick_latest_with_data` assumed NOMIS returns periods in ascending order, in both the
  build and the gate's independent re-implementation - a common-mode assumption. The pull
  now selects the sortable period code and both implementations order by it explicitly.

**Browser QA - interval geometry checked against the data, not just the configuration
(28 August 2026).** The qualifications chart was sampled pixel by pixel and the whisker
caps are painted at exactly the published bounds for all five intervalled estimates -
RQF4+ at 32.0 and 41.2, RQF3 at 19.2 and 27.4, RQF2 at 20.2 and 28.4, other at 2.2 and
6.0, none at 7.1 and 12.9 - and the suppressed RQF1 estimate has no whisker pixels at
all. That is the check the gate cannot make, and it is the evidence that the interval
arithmetic is right rather than merely present. Earlier in the same session the series
band and bar fills were confirmed painted by the same method (250 band pixels, 177
whisker pixels, 26,027 bar pixels) with zero console messages from the page.

**Town Centre Activation Value Model (23 to 24 October 2026).** One Python reference engine
(`analysis/meanwhile-use-2026/src/engine.py`, outside this repo) specifies every calculation. The Excel
workbook was recalculated with the open-source `formulas` package and matched the engine on all 90 checked
values in each of nine cases; the web calculator was run under Node and matched on eleven cases, two of them
testing settings the workbook holds once for all proposals (the UK employment switch, the legacy switch, a
3.5% discount rate and a STEAM override). The cases cover every use, private and council ownership, both
break-clause settings, the council vacancy survey (complete and incomplete), occupations of 2, 9, 12, 18, 24,
30, 48, 60 and 72 months, rateable values from £2,000 to £520,000, the charity, small business and no-relief
rates paths, and a negative net public cost. Not yet tested: local overrides on the Assumptions sheet, the
Results, Sensitivity and Compare sheets beyond an error scan, and the workbook chart, which has not been opened
in Excel. The assumptions register and the build were each reviewed by a separate structured AI-assisted review
session, which reproduced the worked example by hand; its findings (two register blockers, one build blocker on
blank inputs, and method fixes to the let-anyway netting and council-owned rates) were corrected before
publication. N. Adams is the named assurer; independent assurance by a colleague is still recommended before
high-stakes use.

**Productivity model and economic forecasts (3 November to 17 December 2026).** Each model was built to a
brief agreed with N. Adams on 3 November 2026. A robustness plan was written on 4 November before any check
was run (R1 to R7 for the model, F1 to F4 for the forecasts), and a separate structured AI-assisted review of
both methods followed on 10 November, which found both sound with conditions; every finding was fixed. N. Adams
ran the model end to end in his own terminal on 23 November. Each build runs a worked example that rebuilds
the published numbers by hand from the fitted parameters and stops on any mismatch: the model's coefficients,
Gateshead's expected value and range, and the forecasts' first year for every series, for Gateshead and the NEMSA area (the North East region for pay); England's line is the national path itself. The model's
inputs are read from the same frozen figures as the Assessment, and a test proves the panel identical on that
route and the original one. Rerunning on the freeze data moved no coefficient, interval or shipped method. The
forecast robustness checks were rerun on the freeze run on 17 December 2026, and no band changed. Browser QA on
17 December 2026 found and fixed a headline that stopped the model page from rendering on the freeze results
(a within-council term present only in the industry mix model), and a file name shown in place of the
Treasury publication's name on the forecast pages; every tab, filter and input was then exercised with zero
script errors. On 18 December 2026 the model page gained charts of each measure against productivity and of
every council's actual output against its prediction, rebuilt from the published run and checked to reproduce its
fitted values; headlines now state the largest effect each null result allows and split Gateshead's gap as shares
of the gap. The code is available on request as a pack holding the code and the freeze inputs; on 18 December
2026 it reran both models from its own contents and reproduced all 11 result files of the freeze runs exactly. N. Adams is the named assurer; independent assurance by a colleague is still recommended before
high-stakes use.

## 5. Code of Practice for Statistics

Applied voluntarily: definitions and methods published (About tabs + this note); estimates labelled honestly (CIs shown, APS-based measures described as official statistics, not accredited, experimental status declared); revisions explained (back-series revision warnings on regional accounts); sources cited with publication dates on every indicator.

## 6. Known limitations and recommended step-ups

1. **No independent assurer yet** — the single biggest gap against the Aqua Book for anything beyond internal monitoring use.
2. No sensitivity analysis of the polarity classification (e.g. how the quartile-mix chart moves if contested directions flip). Cheap to add if the scorecard starts driving decisions.
3. Amenity per-head rates structurally favour small rural areas; cross-boundary use (Newcastle's amenities) is invisible at LAD level.
4. CI bands are latest-period only; trend charts show point estimates.
5. If any figure feeds a Green Book business case: independent assurance, sensitivity analysis, optimism bias and additionality treatment first (§1).

# Ozone and child asthma emergency visits, New York City, 2016–2025

A worked example for [Fieldwork](https://github.com/fieldwork-app/fieldwork): daily asthma emergency department
visits among children aged 5 to 17 in New York City, with ozone, PM2.5, NO₂ and weather, from the reproducibility
package of Lian et al.

**The counts are not in this repository.** They come from NYC Department of Health and Mental Hygiene's syndromic
surveillance, through EpiQuery, and NYC.gov reserves all rights to them. Fieldwork fetches the authors' package from
Zenodo when the example is opened, checks it by digest, and keeps the table on that device. This repository holds the
workflows and the description of where the table comes from.

## The questions

| Workflow | Nodes | What it shows |
| --- | --- | --- |
| What happened during the June 2023 smoke? | 4 | Daily visits, 1 to 14 June 2023, as bars, and the same days with ozone and PM2.5 |
| How many visits were there each day over ten years? | 2 | All 3,653 days as a table |
| Did visits move with the air? | 3 | Visits, ozone, PM2.5 and temperature, May to July 2023, one panel each on one date axis, 1 to 14 June shaded. Timing, not effect |
| How much does ozone raise visits? | 3 | The authors' model: Poisson regression with 840 year-month-weekday strata, a temperature spline and HAC intervals. 1.061 (1.035–1.088) per 10 ppb, as published |
| Where was the air measured? | 5 | The study area: the five boroughs, with the six ozone monitors whose daily readings the study averages. The map opens the write-up, under Introduction |
| Did the satellite see the city's NO₂? | 9 | Sentinel-5P's tropospheric NO₂ at the four NO₂ monitors, 1 to 14 June 2023, each day's overpass beside the monitor's own reading, matched on monitor and day; where there is no usable satellite value, which gap it is |

**Opening it:** the table node says its rows are not kept in the project. Choose **Fetch the table**: Fieldwork
downloads the authors' package from Zenodo, about 9 MB, checks both digests and reads the daily table. Then run.

**The fifth workflow is the study area.** The package names no emergency department: the outcome is one citywide daily count. What it does place is the air. Each ozone monitor's position is on every row of the authors' site-day file, so Point data reads the monitors from that table once it is totalled to one row per site, taking x as the longitude and y as the latitude, as geopandas' `points_from_xy` does. The boroughs are New York State's five counties from geoBoundaries (US Census TIGER, 2018, public domain), chosen by name; Kings and Richmond are listed with where they lie, because other states have counties of those names.

**The sixth workflow compares, and does not substitute.** The satellite measures the column of NO₂ above a pixel of
about 3.5 by 5.5 km, in mol m⁻²; a monitor measures the air at its inlet, in ppb. The table puts the two side by side
for each monitor and day and names every gap: no overpass, no retrieval (mostly cloud), or below the product's quality
threshold (`qa_value` 0.75). Only the parts of each file the four pixels need are read, about 10 to 15 MB an
overpass, so the run takes minutes. Queens College 2 has no NO₂ reading for 3 to 5 June; those rows are kept and
named *no ground reading*.

The fourth workflow reproduces the authors' ozone result with Fieldwork's Regression widget (experiment 167): coefficient and HAC standard error equal to their archived R result to 12 significant figures.

## The data

| | |
| --- | --- |
| Days | 3,653, from 2016-01-01 to 2025-12-31 |
| Outcome | `count`: citywide asthma-syndrome ED visits, ages 5 to 17; 123,265 in all |
| Exposures | `o3`, `pm25`, `no2`, `tmean`, `prcp`, `rh`, with ready-made lags |
| Source of the table | `Data/Core/Derived/analysis_master_raw_rebuild.csv` in the package, 2,869,419 bytes |

An asthma visit is one whose chief complaint mentions asthma, wheezing or reactive airway, or whose diagnosis is
J45 or R06.2. Syndrome data are not diagnoses, and the city says they "are not exact measures of morbidity".

## What the authors report, to check against

From their archived `Source_Data/Tables/Main_02.csv`, a multipollutant model of the daily count:

| Pollutant | Contrast | Rate ratio (95% CI) |
| --- | --- | --- |
| O₃ | +10 ppb | 1.061 (1.035–1.088) |
| NO₂ | +10 ppb | 1.081 (1.037–1.126) |
| PM2.5 | +10 µg/m³ | 1.011 (0.963–1.062) |

There is no published or preprint paper; these are the authors' archived outputs. A by-hand check needs no model: on
7 June 2023, during the Canadian smoke, 49 visits against a mean of 25 on 1 to 5 June.

## Notes and Writing towards

The project targets **Publication** (`publication`) and **Story Map** (`story-map`), assembled on Fieldwork's live
canvas without fetching or embedding any restricted NYC.gov counts or EPA monitor readings (`0` embedded table rows).

It carries **13 authored notes** across Introduction, Methods, Results, and Discussion, plus a **5-chapter Story Map**
backed by New York City's five-borough and six-ozone-monitor map (*Where was the air measured?*, June 2023 smoke
fortnight, May–July aligned panels, stratified Poisson model RR 1.061 per 10 ppb O₃, and Sentinel-5P vs. ground NO₂)
with **3 Explore stops** (an integrated **Glossary** of air-quality, satellite, and time-series terms; methodological
verification; and study/custody boundaries):

- **1 original Introduction note** preserved verbatim with its bundled diagram (`docs/ground-and-satellite-no2.svg`,
  contrasting Sentinel-5P TROPOMI tropospheric NO₂ columns against street-level monitors).
- **12 illustrative draft notes** (explicitly marked *Draft for practitioner review*) completing the IMRaD outline and
  a plain-language Glossary across all six workflows.

All writable Publication and Story Map draft parts (Title, Subtitle, Introduction, Affiliations/keywords, structured
Abstract, Conclusions, About data and methods, Sources and credits, and Data availability) are populated as
illustrative drafts for practitioner review.

## Glossary

| Term | Meaning in this example |
| --- | --- |
| **Ground-level ozone (O₃, ppb)** | Secondary photochemical pollutant formed from NOₓ and VOCs in sunlight, measured in parts per billion (ppb) at street-level monitors (EPA AQS parameter `44201`)—distinct from stratospheric ozone |
| **NO₂ (ppb vs. mol m⁻²)** | Combustion-related airway irritant and ozone precursor; measured in **ppb** at street-level monitors and as a vertical tropospheric column in **mol m⁻²** (moles per square metre) by satellites |
| **PM2.5 (µg/m³)** | Fine particulate matter ≤ 2.5 µm in aerodynamic diameter (micrograms per cubic metre); peaked at 190 µg/m³ in NYC on 7 June 2023 during Canadian wildfire smoke |
| **EPA AQS** | U.S. EPA Air Quality System regulatory ambient monitoring network (six NYC ozone monitors and four NO₂ monitors here) |
| **`lag02` / `_10` / `tmean_lag03`** | Moving averages across lag days 0–2 (`o3_lag02_10`, `pm25_lag02_10`, `no2_lag02_10`, scaled per +10 ppb or +10 µg/m³) and lag days 0–3 for daily mean temperature (`tmean_lag03`) |
| **Syndromic surveillance (EpiQuery)** | NYC DOHMH daily ED counts for ages 5–17 matching asthma/wheezing/reactive-airway chief complaints or ICD-10 `J45` (asthma) / `R06.2` (wheezing); timely surveillance signal, not confirmed clinical diagnoses |
| **Time-stratified Poisson regression** | Count regression stratified across 840 year–month–weekday strata (10 years × 12 months × 7 weekdays), controlling by design for long-term trends, seasonality, and weekday visit patterns |
| **Rate ratio (RR, 95% CI)** | Multiplicative change in daily ED visits per exposure contrast (O₃ RR `1.061`, 95% CI `1.035–1.088` per +10 ppb, ~6.1% higher daily visits) |
| **Temperature spline** | Smooth nonlinear curve fitted to `tmean_lag03` controlling for heat and cold effects without assuming linearity |
| **HAC standard errors** | Heteroskedasticity- and autocorrelation-consistent variance estimator protecting 95% CIs against overdispersion and day-to-day serial correlation |
| **Sentinel-5P / TROPOMI** | ESA Copernicus satellite instrument providing daily afternoon (~13:30 local) tropospheric NO₂ retrievals (~3.5 × 5.5 km pixels) queried via STAC from Microsoft Planetary Computer (`sentinel-5p-l2-netcdf`) |
| **`qa_value` (≥ 0.75) & named gaps** | Copernicus retrieval quality score (0–1); pixels below 0.75 (typically clouds) are flagged and kept distinct from *no overpass*, *no retrieval*, and *no ground reading* (e.g., Queens College 2 on 3–5 June 2023) |
| **Ecological / citywide design** | Pairs citywide daily ED counts with citywide monitor averages; estimates population-level temporal associations rather than individual exposure or hospital catchments |

## What this does not establish

- That the city's terms permit more than fetching and analysing the authors' openly published package locally.
- That Zenodo will keep the record, or keep serving it to browsers.

## Files

| File | What it holds |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project: six workflows, remote fetch descriptors, five borough outlines, the original Introduction diagram note, Publication target, and illustrative draft notes; no counts and no monitor readings |
| `provenance.json` | The fetch: URL, the file inside the package, both digests |
| `docs/ground-and-satellite-no2.svg` | The diagram in the Introduction's note: what a monitor and the satellite each measure, and how the sixth workflow puts them side by side |
| `manual.json` | How to build all six workflows by hand, step by step. Fieldwork shows it in the Manual tab, and its from-scratch test performs it |

## References

- Lian D, Lin C, Wei J, Lin K, Tang Q, et al. Data and code for: Ambient ozone and pediatric asthma emergency
  department visits in New York City: a 10-year time-series study. Version 1.0. Zenodo.
  [doi:10.5281/zenodo.22757330](https://doi.org/10.5281/zenodo.22757330). Authors' materials CC BY 4.0.
- New York City Department of Health and Mental Hygiene. EpiQuery – Syndromic Surveillance.
  https://nyc.gov/health/epiquery
- US Environmental Protection Agency. Air Quality System, daily ozone (parameter 44201), as the authors' package carries it; custodian named in the package's `Metadata/RAW_SOURCE_FILE_MANIFEST.csv`.
- European Space Agency, Copernicus. Sentinel-5P TROPOMI Level 2 tropospheric NO₂, offline stream, read from Microsoft
  Planetary Computer (`sentinel-5p-l2-netcdf`). Contains modified Copernicus Sentinel data 2023.
- Runfola D, et al. geoBoundaries: A global database of political administrative boundaries. PLoS ONE 2020;15(4):e0231866. [doi:10.1371/journal.pone.0231866](https://doi.org/10.1371/journal.pone.0231866). USA ADM2, release 9469f09, from US Census Bureau MAF/TIGER; public domain.

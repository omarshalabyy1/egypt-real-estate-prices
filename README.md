<p align="center">
  <img width="100%" src="docs/header.svg" alt="Egypt real estate prices. Competing listings compared with our units every week in six Egyptian areas, and the area where our asking price per square metre is furthest from the median of the same type in the same area.">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2DD4BF&center=true&vCenter=true&width=760&lines=Your+price+per+m2+against+the+market;Every+listing%2C+every+week%2C+kept;Who+cut+prices%2C+and+where+the+gap+is+widest" alt="Your price per m2 against the market">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10">
  <img src="https://img.shields.io/badge/Apache_Airflow-3-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow 3">
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 17">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Power_BI-Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
</p>

> 📖 **New to data?** [The project explained, from zero](docs/explained.md): every word, every number and the interview questions, in plain words.

<h3 align="center">Know every week how your asking price per m² compares with the market,<br>who cut prices, and where the gap is widest.</h3>

## The problem

An Egyptian developer or brokerage sells units in New Cairo, the New Capital, Sheikh Zayed and the
other growth areas, against competing listings on <!--nb:sites_read-->6<!--/nb--> listing sites that someone checks by hand,
now and then. Nobody can say, week by week, how our asking price per m² compares with the units
around it, who cut prices, or in which area and compound the gap is widest. The old prices were
never written down, so a cut can only be guessed at, never shown.

## 🛠️ The solution

A pipeline that runs once a week on its own and keeps every asking price it sees.

<p align="center">
  <img width="100%" src="docs/how-it-works.svg" alt="How it works: 01 Collect, asking prices from six listing sites in six areas every week; 02 Check, price, size, area and type on every row, failures set aside with the reason; 03 Store, every price kept with its week, never overwritten; 04 Compare, our units against competing listings in the same area and compound; 05 Report, Power BI gaps by area and developer, and who cut prices.">
</p>

1. **Collect.** Asking prices for units for sale in <!--nb:areas_read-->6<!--/nb--> areas, from <!--nb:sites_read-->6<!--/nb--> listing sites, every week.
2. **Check.** Every row needs a price, a size, an area and a type; a failure is kept with its reason.
3. **Store.** Every asking price goes into the history with its week, never updated or deleted.
4. **Compare.** Our units against the listings of the same type in the same area, by compound and developer.
5. **Report.** Power BI pages for the gaps and for who cut prices, week by week.

### 🔁 The mental model: one strip per area

<p align="center">
  <img width="100%" src="docs/price-gap-by-area.svg" alt="Where our units sit against the market: one strip per area. A band shows the middle half of competing listings by asking price per square metre, a tick shows their median, both over all unit types, and dots show our units. The gap, each unit against the median of the same type in the same area, is written beside each strip, and the share of competing listings cheaper than ours at its right end.">
</p>

Each area is one strip on one price-per-m² scale: the band is the middle half of the competing
listings and the tick is their median, both over all unit types; the dots are our units. The gap
beside the strip compares each unit with the median of the same type in the same area, so a dot
left of the tick can still ask more than the units of its own type. Every week is kept, so the same
picture can be drawn for any earlier week, and a cut is a listing asking less per m² than it did
the week before.

## 📸 The pipeline running

The weekly run of <!--nb:latest_run_week-->4 October 2026<!--/nb--> in Airflow, and the warehouse tables it wrote.

<p align="center">
  <img width="49%" src="docs/screenshots/airflow-grid.png" alt="Airflow grid view of the weekly DAG: every task of the run green">
  <img width="49%" src="docs/screenshots/airflow-graph.png" alt="Airflow graph view: one extract task per site, then load_silver, build_gold and report">
</p>
<p align="center"><sub>Left: the grid view, every task of the run green. Right: the graph, one extract per site, then load_silver, build_gold and report.</sub></p>

<p align="center">
  <img width="49%" src="docs/screenshots/airflow-load-silver-log.png" alt="The load_silver task log: pages and counts per site and area, ending with the week's reconciled totals">
  <img width="49%" src="docs/screenshots/warehouse-run-log.png" alt="silver.run_log summed per site: parsed, skipped, duplicate, saved and quarantined rows, each site reconciled">
</p>
<p align="center"><sub>Left: the load_silver log, ending with the week's totals. Right: silver.run_log per site, where parsed = skipped + duplicate + saved + quarantined.</sub></p>

<p align="center">
  <img width="49%" src="docs/screenshots/warehouse-quarantine.png" alt="silver.quarantine grouped by reason and site: every rejected row kept with its reason">
</p>
<p align="center"><sub>silver.quarantine by reason and site: a rejected row is kept with its reason, never dropped.</sub></p>

## 📈 The result

<p align="center">
  <img src="https://user-images.githubusercontent.com/74038190/221352987-68da234d-4d62-4e9d-9d7f-098dc657c2dc.gif" width="100" alt="Moving chart">
</p>

**<!--nb:listings_compared-->5,619<!--/nb--> competing listings compared with our units across <!--nb:areas_read-->6<!--/nb-->
areas and <!--nb:sites_read-->6<!--/nb--> sites: the widest gap is
in <!--nb:widest_gap_area-->6th of October<!--/nb-->, at <!--nb:widest_gap_pct-->+7.4<!--/nb-->% against the
median of the same type in the same area.** The checks behind every number are in [the notebook](analysis/analysis.ipynb).

- **<!--nb:price_observations-->5,757<!--/nb--> asking prices** kept
  over <!--nb:run_weeks_phrase-->1 weekly run<!--/nb-->
  (<!--nb:first_run_week-->4 October 2026<!--/nb--> to <!--nb:latest_run_week-->4 October 2026<!--/nb-->).
- **<!--nb:compounds_covered-->1,152<!--/nb--> compound names** (as the sites write them)
  from <!--nb:developers_covered-->307<!--/nb--> developers covered, against our <!--nb:our_units-->60<!--/nb--> units.
- **<!--nb:share_listings_cheaper_than_ours-->50.4<!--/nb-->% of the <!--nb:listings_in_our_types-->4,929<!--/nb--> competing listings** in
  the areas and types where we have units ask less per m² than our median unit of that type and area.
- **<!--nb:quarantined_rows-->41<!--/nb--> rows set aside** with their reason
  (<!--nb:quarantine_share_pct-->0.7<!--/nb-->% of all rows checked), most often "<!--nb:i12_top_reason-->price per m² outside 10,000 to 400,000<!--/nb-->"
  (<!--nb:i12_top_reason_rows-->29<!--/nb--> rows); every run's counts reconcile site by site and area by area.
- **<!--nb:i1_premium_pct-->114.2<!--/nb-->% more per m²** asked in <!--nb:i1_dearest_area-->North Coast<!--/nb--> than
  in <!--nb:i1_cheapest_area-->New Capital<!--/nb-->, the cheapest area, comparing median asking prices.
- **The 90th percentile <!--nb:i10_widest_p90_over_p10_pct-->369.1<!--/nb-->% above the 10th** in asking price per m²
  in <!--nb:i10_widest_area-->North Coast<!--/nb-->, the widest spread; the narrowest is <!--nb:i10_narrowest_area-->Mostakbal City<!--/nb-->, at <!--nb:i10_narrowest_p90_over_p10_pct-->218.6<!--/nb-->%.
- **<!--nb:i5_types_lower_in_largest_band-->7<!--/nb--> of <!--nb:i5_types_compared-->9<!--/nb--> unit types** ask less per m² in their largest size band
  than in their smallest; different listings side by side, not the effect of size.
- **Index <!--nb:i3_top_index-->219<!--/nb--> for <!--nb:i3_top_developer-->ADD Properties<!--/nb-->**, the dearest of <!--nb:i3_developers-->48<!--/nb--> developers
  with 10 or more listings (100 = the area median); the lowest is <!--nb:i3_bottom_developer-->Amer Group<!--/nb--> at <!--nb:i3_bottom_index-->62<!--/nb-->.
- **Nawy above Dubizzle in <!--nb:i6_nawy_above_areas-->6<!--/nb--> of <!--nb:i6_areas_compared-->6<!--/nb--> areas** by median asking price per m²;
  Nawy shows mostly developers' launch prices and Dubizzle is a resale marketplace, the likely reason.
- **From <!--nb:i11_lowest_read_pct-->0.1<!--/nb-->% to <!--nb:i11_highest_read_pct-->12.5<!--/nb-->% of each site's own count** read each week,
  from <!--nb:i11_lowest_site-->Bayut Egypt<!--/nb--> to <!--nb:i11_highest_site-->realestate.eg<!--/nb-->: a sample of each site, not all of it.

### 🖼️ Every chart from the notebook

<p align="center">
  <img width="100%" src="docs/listings-by-area.png" alt="Competing listings read in each area, by site, latest run week">
</p>
<p align="center"><sub>Competing listings read in each area, stacked by site.</sub></p>

<p align="center">
  <img width="49%" src="docs/gap-by-area.png" alt="Median gap of our units by area, each unit against the median of the same type in the same area">
  <img width="49%" src="docs/insight-14-units-against-market.png" alt="One amber dot per unit of ours: its gap against the median of the same type in the same area">
</p>
<p align="center"><sub>Left: our median gap by area. Right: every unit of ours against its market, one amber dot each.</sub></p>

<p align="center">
  <img width="49%" src="docs/insight-1-area-ranking.png" alt="Median asking price per square metre by area, with the middle half of the listings">
  <img width="49%" src="docs/insight-10-price-spread.png" alt="Box plot per area: middle half of asking prices per square metre, whiskers from the 10th to the 90th percentile">
</p>
<p align="center"><sub>Left: areas ranked by median price per m². Right: the spread in each area, 10th to 90th percentile.</sub></p>

<p align="center">
  <img width="100%" src="docs/insight-2-type-by-area.png" alt="Heatmap of median asking price per square metre by area and unit type, with the count in each cell">
</p>
<p align="center"><sub>Median price per m² by area and unit type, with n in each cell; small groups are not measured.</sub></p>

<p align="center">
  <img width="49%" src="docs/insight-3-developer-index.png" alt="Developer price index against the area median, the top five and the bottom five">
  <img width="49%" src="docs/insight-4-compounds.png" alt="The cheapest and the dearest compound in each area by median asking price per square metre">
</p>
<p align="center"><sub>Left: developers against their area median (100). Right: the cheapest and the dearest compound in each area.</sub></p>

<p align="center">
  <img width="100%" src="docs/insight-5-size-and-bedrooms.png" alt="Median price per square metre by unit type and size band, and median asking price per bedroom">
</p>
<p align="center"><sub>Price per m² by size band, and price per bedroom: listings side by side, not the effect of size.</sub></p>

<p align="center">
  <img width="49%" src="docs/insight-6-site-differences.png" alt="Median asking price per square metre by site and area, one dot per site">
  <img width="49%" src="docs/insight-8-our-units.png" alt="Our ten units furthest above the median of the same type in the same area">
</p>
<p align="center"><sub>Left: each site's median in each area. Right: our ten units furthest above their market.</sub></p>

<p align="center">
  <img width="100%" src="docs/insight-13-site-and-type.png" alt="Heatmap of listings per site and unit type, latest run week">
</p>
<p align="center"><sub>Listings per site and unit type, pooled over sites.</sub></p>

<p align="center">
  <img width="49%" src="docs/insight-11-coverage.png" alt="Listings read as a share of each site's own stated count, per site">
  <img width="49%" src="docs/insight-12-set-aside-by-reason.png" alt="Rows skipped, duplicated or quarantined, by reason and site">
</p>
<p align="center"><sub>Left: listings read against each site's own count. Right: rows set aside, by reason and site.</sub></p>

<p align="center">
  <img width="49%" src="docs/insight-7-cross-site-duplicates.png" alt="Share of each site's listings with a likely twin on another site, an estimate">
  <img width="49%" src="docs/price-cuts-by-week.png" alt="Listings that asked less, or more, per square metre than the week before, by run week">
</p>
<p align="center"><sub>Left: listings with a likely twin on another site, about <!--nb:i7_twin_share_pct-->1.7<!--/nb-->%, an estimate. Right: cuts and rises by run week, <!--nb:price_cuts-->0<!--/nb--> cuts in the latest run week.</sub></p>

## 📦 For developers and brokerages

Each week you get your asking price per m² against the competing listings by area, compound and developer,
the listings that cut their price, and a refreshed Power BI report; the run prints the weekly summary
and sends no email. From you I need your units as one CSV (area, compound, type, size m² and asking
price) and the areas to watch. It runs as one Docker stack, weekly, on your machine or hosted by me.

## 📊 Power BI

The report reads the warehouse directly. The [powerbi/](powerbi/) folder rebuilds it from an
empty file by copy and paste: the queries, the model, every measure, every visual with its fields,
the theme, and the numbers each card must show.
<!-- Screenshots of the three pages go here once the report is built: powerbi/screenshots/ -->

## ▶️ Run it

<p align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="100" alt="Code">
</p>

You need Docker Desktop.

```bash
git clone https://github.com/omarshalabyy1/egypt-real-estate-prices
cd egypt-real-estate-prices
cp .env.example .env          # set WAREHOUSE_PASSWORD
docker compose up -d --build  # Airflow on port 8101, warehouse on port 5451
```

Open Airflow, unpause `egypt_real_estate_prices` and trigger it, from its page (Trigger DAG) or by
the API with a logical date. It then runs once a week on its own; a week already read is skipped,
so a rerun gives the same rows.

Then the numbers and the tests, in a virtual environment, with the stack still up:

```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r analysis/requirements.txt
jupyter lab analysis/analysis.ipynb  # or headless:
python -m jupyter nbconvert --to notebook --execute --inplace analysis/analysis.ipynb
pip install -r requirements.txt pytest
export $(grep -E '^(WAREHOUSE_PASSWORD|WAREHOUSE_PORT)=' .env)  # else the warehouse tests skip
pytest
```

Bayut Egypt and Aqarmap are read once a week, before the run, by `python fetch_bayut_aqarmap.py`
in a visible browser window on my machine; before the first browser run, `pip install playwright`
and `python -m playwright install chromium`. I handle any check, cookie banner or login myself, and
the session is kept in `.browser-profile/` (gitignored, never committed). A fresh clone rebuilds
its history by a live read of the sites, because the raw pages stay on the machine: they contain
sellers' contact details. A live read takes at least <!--nb:live_read_minutes_estimate-->40<!--/nb--> minutes: the pauses alone, from this week's pages
on the slowest site at one request every <!--nb:live_read_request_seconds-->2.5<!--/nb--> seconds, before the sites' own response time (the automated sites are read in parallel).

| Where | What |
|---|---|
| [tracker.py](tracker.py) | The steps: extract, transform, load, build gold, report; one function each |
| [sites.py](sites.py) | Reading and parsing Property Finder Egypt, Dubizzle (OLX) Egypt and Nawy |
| [browser_sites.py](browser_sites.py) | Parsing the saved Bayut Egypt and Aqarmap pages |
| [fetch_bayut_aqarmap.py](fetch_bayut_aqarmap.py) | The weekly browser run for Bayut Egypt and Aqarmap |
| [dags/egypt_prices.py](dags/egypt_prices.py) | The weekly Airflow DAG `egypt_real_estate_prices` |
| [sql/schema.sql](sql/schema.sql) | The bronze, silver and gold tables and the gold views |
| [docs/architecture.drawio.svg](docs/architecture.drawio.svg) | The bronze, silver and gold layers, and what runs them |
| [config/client.yaml](config/client.yaml) | Every client value: the areas and each site's search address for them, the sites and their pace, the rules, the schedule, the colours |
| [data/input/](data/input/) | Our units ([columns](data/input/README.md)), checked before the warehouse is touched |
| [make_units.py](make_units.py) | How our units were made (run once) |
| [analysis/](analysis/) | The notebook behind every number |
| [powerbi/](powerbi/) | The report, step by step |
| [tests/](tests/) | Page parsing for every site, and the checks |

## 🏗️ For engineers

The sources, the three layers and what runs them:

![High level architecture: six listing sites and two client files feed Bronze (raw pages on disk and bronze.fetch_log), Silver (6 checked tables, 6 CHECK constraints) and Gold on PostgreSQL 17 (2 facts, 5 dimensions, 6 views), read by Power BI, the notebook and the report task; Airflow runs the weekly DAG](docs/architecture.drawio.svg)

Every table and view in the warehouse and the tables it is built from, one line per read in the code:

![Data flow: the pages on disk load bronze.fetch_log and four silver tables, client.yaml and our_units.csv load silver.area and silver.our_unit, gold.build() fills five dimensions and two facts, six gold views read the facts, and Power BI loads 12 gold tables and views](docs/data-flow.drawio.svg)

The star schema of the gold layer, every column with its type and keys:

![Star schema: fact_listing_price references dim_site, dim_week, dim_area, dim_compound and dim_property_type; fact_our_unit references dim_area, dim_compound and dim_property_type](docs/star-schema.drawio.svg)

Power BI loads the facts through `gold.pooled_listing_price`, which leaves out a Bayut Egypt row that copies a Dubizzle ad.

## 🗂️ Data

- **Competing listings:** residential units for sale in <!--nb:areas_read-->6<!--/nb--> areas (New Cairo, New Capital, Sheikh
  Zayed, 6th of October, North Coast and Mostakbal City), asking prices as each site shows them on
  the day of the run.
  - Read by the weekly Airflow run, one request every 2.5 seconds:
    [realestate.eg](https://realestate.eg),
    [Property Finder Egypt](https://www.propertyfinder.eg),
    [Dubizzle (OLX) Egypt](https://www.dubizzle.com.eg) and
    [Nawy](https://www.nawy.com).
  - Read once a week by a visible browser on one machine, one page every 5 seconds:
    [Bayut Egypt](https://www.bayut.eg) and [Aqarmap](https://aqarmap.com.eg).
- **No contact data:** contact details are kept neither in the warehouse nor in the repo; the raw
  pages stay on the machine that read them.
- **Our units** ([data/input/our_units.csv](data/input/our_units.csv)) are made up by
  [make_units.py](make_units.py): units inside real compounds seen on the sites, each priced near
  the market for its type and area, some above and some below. The client is not named; the
  competing listings are real.

<p align="center">
  <img width="100%" src="docs/footer.svg" alt="Price every unit against its market, every week.">
</p>

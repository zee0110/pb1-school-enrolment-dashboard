# NSW School Enrolment & Capacity Performance Dashboard (Power BI)

An interactive Power BI dashboard that monitors government school enrolments,
year-on-year growth, and **capacity utilisation** across NSW regions — built to
help a department identify where schools are running out of room and which
regions need investment.

> **Tooling:** Microsoft Power BI Desktop · Star-schema data model · DAX measures
> · Power Query load. Three report pages: Executive Summary, Capacity & Risk,
> and a Geographic View.

---

## Dashboard preview

### Executive Summary
![Executive Summary](images/01_executive_summary.png)

### Capacity & Risk
![Capacity & Risk](images/02_capacity_risk.png)

### Geographic View
![Geographic View](images/03_geographic_view.png)

---

## The business problem

NSW government schools face uneven enrolment pressure: some regions are growth
corridors where schools exceed built capacity, while others are stable or
declining. Senior decision-makers need a single, plain-language view of **where
capacity risk is concentrated** to prioritise infrastructure funding and
planning.

**Key questions answered**
- How are total enrolments trending over time, and where is growth fastest?
- Which schools are operating **at or over capacity**, and in which regions?
- What share of schools are over capacity right now?
- How does capacity pressure vary geographically across NSW?

**Stakeholders:** asset/infrastructure planning teams, regional directors,
executive/finance (capital prioritisation), and policy teams.

---

## Data model (star schema)

A classic star schema — one fact table joined to two dimensions:

```
        dim_year                         dim_school
      (Year, label)                 (SchoolCode, name, type,
            |                        region, remoteness, lat/long,
            |  Year                  capacity)
            |                              |  SchoolCode
            +---------- fact_enrolment ----+
                 (SchoolCode, Year,
                  Enrolments, FTE, Capacity)
```

- **`fact_enrolment`** — one row per school per year (the measures).
- **`dim_school`** — one row per school (descriptive attributes for slicing).
- **`dim_year`** — one row per year (the time dimension).
- Relationships: `fact_enrolment[SchoolCode]` → `dim_school[SchoolCode]` (many-to-one),
  `fact_enrolment[Year]` → `dim_year[Year]` (many-to-one).

---

## Key measures (DAX)

| Measure | Purpose |
|---|---|
| `Total Enrolments` | Sum of enrolments in the current filter context |
| `Current Year Enrolments` | Enrolments for the latest year |
| `Prior Year Enrolments` | Enrolments for the previous year |
| `YoY Growth %` | Year-on-year enrolment growth |
| `Total Capacity` | Built capacity (latest year) |
| `Utilisation %` | Current enrolments ÷ capacity |
| `Schools Over Capacity` | Count of schools where enrolments > capacity |

Full DAX definitions are in [`docs/dax_measures.md`](docs/dax_measures.md).

---

## Key insights (illustrative data)

- Average capacity utilisation across schools is ~92%, with **47 of 160 schools
  over 100% capacity** in the latest year.
- Capacity pressure concentrates in Sydney growth-corridor regions
  (Parramatta, Outer South West), while outer-regional areas are stable or
  declining.
- Enrolment growth is steady overall, with a small dip in 2020–2021.

**Recommendation:** prioritise capital/planning investment in the
highest-utilisation growth-corridor regions, and monitor schools crossing the
90% utilisation threshold as an early-warning indicator.

---

## How to open / reproduce

1. Install **Power BI Desktop** (free, Windows) from the Microsoft Store.
2. Download this repository.
3. Open `PB1_School_Enrolment_Dashboard.pbix`.
4. If prompted about data sources, point the three queries at the CSVs in
   `data/` (Home → Transform data → Data source settings).

---

## About the data

This project uses a **simulated dataset** calibrated to the real structure and
scale of the data.NSW *“NSW government school locations and student enrolment
numbers”* master dataset and ABS Regional Population. The schema, column names
and joins mirror the real dataset so the dashboard can be re-pointed at real
data. **The numbers are illustrative and are not official statistics.**

Real source (for the live version):
- data.NSW — NSW public schools master dataset:
  <https://data.nsw.gov.au/data/dataset/nsw-education-nsw-public-schools-master-dataset>
- ABS Regional Population by age and sex:
  <https://www.abs.gov.au/statistics/people/population/regional-population-age-and-sex/latest-release>

---

## Repository structure

```
pb1-school-enrolment-dashboard/
├── README.md
├── PB1_School_Enrolment_Dashboard.pbix
├── data/
│   ├── fact_enrolment.csv
│   ├── dim_school.csv
│   └── dim_year.csv
├── images/
│   ├── 01_executive_summary.png
│   ├── 02_capacity_risk.png
│   └── 03_geographic_view.png
└── docs/
    └── dax_measures.md
```

---

## Tools & techniques

Power BI Desktop · Power Query · star-schema modelling · DAX (CALCULATE, DIVIDE,
DISTINCTCOUNT, time comparisons) · conditional formatting · map visual ·
interactive slicers · executive dashboard design.

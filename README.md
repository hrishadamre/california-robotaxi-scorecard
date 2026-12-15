<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&height=160&color=0:0B1F2A,55:0F4C5C,100:0E9AA7&text=California%20Robotaxi%20Scorecard&fontColor=ffffff&fontSize=38&fontAlignY=42&desc=From%20testing%20to%20millions%20of%20paid%20rides%20%C2%B7%20How%20is%20autonomous%20mobility%20performing%3F&descAlignY=72&descSize=15" alt="California Robotaxi Scorecard" /></p>

<p align="center">
  <b>Robotaxis are no longer just an experiment. With millions of paid driverless trips completed, the real question is whether they can operate reliably, efficiently and at scale.</b>
</p>

<p align="center">
  An independent analysis of robotaxi growth, operational efficiency, safety and California's autonomous vehicle permit landscape, built on public data.<br>
  <sub>Reporting period: December 2024 &ndash; June 2026 (CPUC operational data)</sub>
</p>

<p align="center">
  <a href="https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/"><img src="https://img.shields.io/badge/Explore%20Dashboards-Showcase-0E7C86?style=for-the-badge&logo=googlechrome&logoColor=E6FFFA&labelColor=0B1F2A" alt="Explore the dashboards" /></a>
  <a href="docs/reports/California_Robotaxi_Scorecard.pdf"><img src="https://img.shields.io/badge/Full%20Report-PDF-0E7C86?style=for-the-badge&logo=adobeacrobatreader&logoColor=E6FFFA&labelColor=0B1F2A" alt="Full report PDF" /></a>
  <a href="https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix"><img src="https://img.shields.io/badge/Download-Power%20BI%20File-0E7C86?style=for-the-badge&logo=powerbi&logoColor=E6FFFA&labelColor=0B1F2A" alt="Download the Power BI file" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Extraction-0F4C5C?style=flat-square&logo=python&logoColor=FFFFFF&labelColor=0B1F2A" alt="Python" />
  <img src="https://img.shields.io/badge/DuckDB-Analytics%20Database-0F4C5C?style=flat-square&logo=duckdb&logoColor=FFFFFF&labelColor=0B1F2A" alt="DuckDB" />
  <img src="https://img.shields.io/badge/dbt-Models%20%26%20Tests-0F4C5C?style=flat-square&logo=dbt&logoColor=FFFFFF&labelColor=0B1F2A" alt="dbt" />
  <img src="https://img.shields.io/badge/Power%20BI-DAX%20%26%20Power%20Query-0F4C5C?style=flat-square&logo=powerbi&logoColor=FFFFFF&labelColor=0B1F2A" alt="Power BI" />
</p>

---

## The big picture

| **19.15M** | **2.3×** | **95.2%** | **7.07** |
| :---: | :---: | :---: | :---: |
| Completed trips | Quarterly trip growth | Overall trip fulfilment | Reported collisions per 100K trips |

---

## What does the data tell us?

### 01 — Robotaxi adoption is picking up speed

[![Robotaxi growth overview](docs/dashboard/overview.png)](docs/dashboard/overview.png)

Quarterly completed trips grew from **1.82 million in Q1 2025 to 4.22 million in Q2 2026**, more than doubling over five quarters.

Across the reporting period, 95.2% of trip requests were fulfilled.

**Why it matters:** Growing trip volumes alongside relatively consistent fulfilment suggest that the service has accommodated substantially higher trip demand.

---

### 02 — More miles with riders, less time sitting idle

[![Service performance](docs/dashboard/service.png)](docs/dashboard/service.png)

Growth is only part of the story. How efficiently vehicles are being used is equally important.

| Operational metric | Q1 2025 | Q2 2026 |
| :--- | ---: | ---: |
| Rider-mile share | 50.1% | **58.9%** |
| Idle minutes per trip | 27.7 | **16.6** |
| Distinct service-area census tracts | 1,496 | **1,796** |
| Trip fulfilment | 95.9% | **95.0%** |

Vehicles recorded a higher share of miles with riders and fewer idle minutes per trip, while fulfilment remained close to 95%.

**Why it matters:** Monitoring vehicle utilization alongside service reliability provides a more meaningful picture of operational efficiency than trip growth alone.

---

### 03 — More trips, but what about safety?

[![Safety performance](docs/dashboard/safety.png)](docs/dashboard/safety.png)

Across six quarters with available CPUC incident coverage:

| Reported collisions | Injury collisions | Collisions / 100K trips | Injury collisions / 100K trips |
| :---: | :---: | :---: | :---: |
| **1,316** | **99** | **7.07** | **0.53** |

Observed quarterly collision rates ranged from **6.24 to 7.60 per 100,000 trips**, despite substantial growth in completed trips.

**Why it matters:** Collision rates provide more context than collision counts alone when trip volumes are changing. Confidence intervals help communicate uncertainty rather than overstate quarter-to-quarter differences.

---

### 04 — How does Waymo compare with human drivers?

[![Human-driver benchmark](docs/dashboard/human-benchmark.png)](docs/dashboard/human-benchmark.png)

Waymo's published injury-reported crash benchmark across its combined operating locations shows:

| Waymo | Human-driver benchmark |
| :---: | :---: |
| **0.67** | **3.14** |
| Crashes per million miles | Crashes per million miles |

The published comparison indicates a **78.5% lower crash rate**, with a confidence interval of 74.6%–81.9%.

This is a specific, company-published benchmark comparison, not a universal conclusion about autonomous vehicle safety.

---

### 05 — Testing is one thing. Deployment is another.

[![California permit landscape](docs/dashboard/permit-ladder.png)](docs/dashboard/permit-ladder.png)

| Testing with a driver | Driverless testing | Deployment |
| :---: | :---: | :---: |
| **25 companies** | **6 companies** | **3 companies** |

California's permit reference lists show fewer deployment permit holders than testing permit holders.

**Why it matters:** Regulatory authorization is an important part of understanding autonomous vehicle commercialization. Testing permits, deployment permits and actual paid passenger operations represent different things.

Permit categories can overlap, and reference lists have different update dates.

---

## What should businesses pay attention to?

| Business question | What to monitor |
| :--- | :--- |
| Can the service scale reliably? | Trip growth alongside fulfilment rates. |
| Are vehicles being used efficiently? | Rider-mile share and idle minutes per trip. |
| How is safety changing as operations grow? | Exposure-adjusted collision and injury rates, with uncertainty. |
| Where does commercial expansion stand? | Regulatory authorization, service-area coverage and actual operating activity. |

Together, these indicators provide a starting point for evaluating robotaxi performance without relying on trip volumes or isolated safety statistics alone.

---

## Behind the numbers

[![Data pipeline and validation](docs/dashboard/methods.png)](docs/dashboard/methods.png)

| CPUC source files | Raw data | dbt models | Analytical fact tables |
| :---: | :---: | :---: | :---: |
| **362** | **~8 GB** | **20** | **9** |

The analysis is supported by **33 dbt validation tests — 30 passes, 3 documented warnings and zero failures**. An additional 12 Power BI safety regression checks passed.

Built with Python, SQL, DuckDB, dbt, Power Query, DAX and Power BI.

[Technical reference and how to reproduce it →](TECHNICAL.md)

---

## A few things worth knowing

- December 2024 is a partial quarter and lacks CPUC incident coverage. It is excluded from collision-rate calculations.
- Federal crash reporting requirements changed on June 16, 2025, limiting direct comparisons across the change.
- Waymo's mileage-based human-driver benchmarks are not directly comparable with CPUC trip-based collision rates.
- Missing incident coverage is not treated as zero collisions. Redacted information is not inferred.

---

## Explore the project

[Dashboard showcase](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) · [PDF report](docs/reports/California_Robotaxi_Scorecard.pdf) · [Power BI file (PBIX)](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix) · [Power BI source](powerbi/) · [Technical reference](TECHNICAL.md) · [dbt docs](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/) · [Release v1.0](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/tag/v1.0.0)

The online showcase shows static dashboard previews. Download the PBIX to explore the interactive report in Power BI Desktop on Windows.

---

## Data sources

- [California Public Utilities Commission](https://www.cpuc.ca.gov/)
- [California Department of Motor Vehicles](https://www.dmv.ca.gov/)
- [Waymo Safety Impact Hub](https://waymo.com/safety/impact/)

---

**Hrishad Amre**

Independent portfolio analysis using publicly available autonomous vehicle data. Not affiliated with Waymo, CPUC or California DMV.

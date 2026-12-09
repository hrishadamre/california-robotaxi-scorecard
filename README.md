
# California Robotaxi Scorecard

### From testing to millions of paid rides — how is autonomous mobility actually performing?

Robotaxis are no longer just an experiment. With millions of paid driverless trips completed, the interesting question is not simply whether autonomous vehicles can operate, but whether they can operate reliably, efficiently and at scale.

This independent analysis explores robotaxi growth, operational efficiency, safety and California's autonomous vehicle permit landscape using publicly available data.

**Reporting period:** December 2024 – June 2026 (CPUC operational data)

[![Explore Dashboards](https://img.shields.io/badge/Explore%20Dashboards-008C95?style=for-the-badge)](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/)
[![View Full Report](https://img.shields.io/badge/View%20Full%20Report-334155?style=for-the-badge)](docs/reports/California_Robotaxi_Scorecard.pdf)
[![Download Power BI](https://img.shields.io/badge/Download%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix)

---

## The big picture

| **19.15M** | **2.3×** | **95.2%** | **7.07** |
| :---: | :---: | :---: | :---: |
| Completed trips | Quarterly trip growth¹ | Overall trip fulfilment | Reported collisions per 100K trips² |

¹ Q1 2025 to Q2 2026.  
² Calculated across quarters with available CPUC incident coverage.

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

[Technical documentation and reproduction guide →](TECHNICAL.md)

[Explore the dbt data model and lineage →](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/)

---

## A few things worth knowing

- December 2024 is a partial quarter and lacks CPUC incident coverage. It is excluded from collision-rate calculations.
- Federal crash reporting requirements changed on June 16, 2025, limiting direct comparisons across the change.
- Waymo's mileage-based human-driver benchmarks are not directly comparable with CPUC trip-based collision rates.
- Missing incident coverage is not treated as zero collisions. Redacted information is not inferred.

---

## Explore the project

| Resource | Access |
| :--- | :--- |
| Public dashboard showcase | [Explore dashboards](https://hrishadamre.github.io/california-robotaxi-scorecard/showcase/) |
| Complete six-page report | [View PDF](docs/reports/California_Robotaxi_Scorecard.pdf) |
| Interactive Power BI report | [Download PBIX](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/download/v1.0.0/California_Robotaxi_Scorecard.pbix) |
| Power BI source project | [Browse PBIP files](powerbi/) |
| Technical documentation | [Architecture and setup](TECHNICAL.md) |
| Data pipeline | [Pipeline documentation](pipeline/README.md) |
| dbt documentation | [Explore data lineage](https://hrishadamre.github.io/california-robotaxi-scorecard/dbt/) |
| Project release | [Version 1.0](https://github.com/hrishadamre/california-robotaxi-scorecard/releases/tag/v1.0.0) |

The online showcase provides static dashboard previews. Download the PBIX to explore the interactive report using Power BI Desktop on Windows.

---

## Data sources

- [California Public Utilities Commission](https://www.cpuc.ca.gov/)
- [California Department of Motor Vehicles](https://www.dmv.ca.gov/)
- [Waymo Safety Impact Hub](https://waymo.com/safety/impact/)

---

**Hrishad Amre**

Independent portfolio analysis using publicly available autonomous vehicle data. Not affiliated with Waymo, CPUC or California DMV.

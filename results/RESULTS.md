# Results

Latest run: **2026-11-16 11:56 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,541 |
| Debris fragments | 2,678 |
| Payloads | 15,858 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 46 |
| Closest ISS approach | 0.0 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1988 | 287 – 3128 | 98.9 |
| Cosmos 2251 (2009 collision) | 580 | 274 – 1606 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 459 – 1317 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 309 – 431 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,678 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.97 |
| Homogeneity | 0.98 |
| Completeness | 0.90 |
| Left as noise | 2% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 2 |
| Cosmos 2251 (2009 collision) | 0 | 575 | 0 | 5 |
| Fengyun-1C (2007 ASAT test) | 1960 | 0 | 0 | 28 |
| Iridium 33 (2009 collision) | 0 | 0 | 101 | 7 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 17 Nov 10:30 UTC | PROGRESS-MS 34 | PAYLOAD | 0.0 | 0.0 | HIGH |
| 17 Nov 08:57 UTC | PROGRESS-MS 34 | PAYLOAD | 0.0 | 0.0 | HIGH |
| 17 Nov 07:24 UTC | PROGRESS-MS 34 | PAYLOAD | 0.0 | 0.0 | HIGH |
| 17 Nov 11:16 UTC | PROGRESS-MS 34 | PAYLOAD | 0.0 | 0.0 | HIGH |
| 17 Nov 05:51 UTC | PROGRESS-MS 34 | PAYLOAD | 0.0 | 0.0 | HIGH |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

# Results

Latest run: **2026-12-14 19:55 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,453 |
| Debris fragments | 2,683 |
| Payloads | 15,766 |
| Rocket bodies | 4 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 15 |
| Closest ISS approach | 5.58 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1993 | 249 – 3097 | 98.9 |
| Cosmos 2251 (2009 collision) | 581 | 373 – 1607 | 74.0 |
| Iridium 33 (2009 collision) | 107 | 452 – 1316 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 295 – 429 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,683 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.96 |
| Homogeneity | 0.98 |
| Completeness | 0.89 |
| Left as noise | 2% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 2 |
| Cosmos 2251 (2009 collision) | 0 | 577 | 0 | 4 |
| Fengyun-1C (2007 ASAT test) | 1962 | 0 | 0 | 31 |
| Iridium 33 (2009 collision) | 0 | 0 | 99 | 8 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 15 Dec 00:07 UTC | TIGER-7 | PAYLOAD | 5.58 | 6.59 | LOW |
| 15 Dec 05:22 UTC | STARLINK-2468 | PAYLOAD | 9.99 | 12.12 | LOW |
| 15 Dec 17:10 UTC | STARLINK-1807 | PAYLOAD | 10.27 | 11.04 | LOW |
| 15 Dec 00:53 UTC | TIGER-7 | PAYLOAD | 11.44 | 6.6 | LOW |
| 15 Dec 04:36 UTC | STARLINK-2468 | PAYLOAD | 14.07 | 12.11 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

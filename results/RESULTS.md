# Results

Latest run: **2026-11-23 13:30 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,514 |
| Debris fragments | 2,679 |
| Payloads | 15,830 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 16 |
| Closest ISS approach | 4.37 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1988 | 281 – 3122 | 98.9 |
| Cosmos 2251 (2009 collision) | 581 | 375 – 1607 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 455 – 1317 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 305 – 430 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,679 |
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
| Cosmos 2251 (2009 collision) | 0 | 577 | 0 | 4 |
| Fengyun-1C (2007 ASAT test) | 1959 | 0 | 0 | 29 |
| Iridium 33 (2009 collision) | 0 | 0 | 101 | 7 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 23 Nov 14:12 UTC | FLOCK 4BE-19 | PAYLOAD | 4.37 | 14.76 | LOW |
| 23 Nov 14:59 UTC | FLOCK 4BE-19 | PAYLOAD | 11.89 | 14.75 | LOW |
| 23 Nov 18:07 UTC | TANAGER-1 | PAYLOAD | 15.71 | 14.68 | LOW |
| 24 Nov 01:25 UTC | STARLINK-2121 | PAYLOAD | 16.25 | 3.95 | LOW |
| 23 Nov 17:07 UTC | STARLINK-3628 | PAYLOAD | 17.97 | 0.24 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

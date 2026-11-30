# Results

Latest run: **2026-11-30 14:15 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,492 |
| Debris fragments | 2,678 |
| Payloads | 15,811 |
| Rocket bodies | 3 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 15 |
| Closest ISS approach | 5.01 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1987 | 273 – 3114 | 98.9 |
| Cosmos 2251 (2009 collision) | 581 | 375 – 1607 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 430 – 1316 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 303 – 430 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,678 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.97 |
| Homogeneity | 0.98 |
| Completeness | 0.92 |
| Left as noise | 1% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 2 |
| Cosmos 2251 (2009 collision) | 0 | 577 | 0 | 4 |
| Fengyun-1C (2007 ASAT test) | 1964 | 0 | 0 | 23 |
| Iridium 33 (2009 collision) | 0 | 0 | 104 | 4 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 30 Nov 20:40 UTC | STARLINK-1350 | PAYLOAD | 5.01 | 2.01 | LOW |
| 01 Dec 07:24 UTC | FLOCK 4BE-17 | PAYLOAD | 8.25 | 13.69 | LOW |
| 01 Dec 08:10 UTC | STARLINK-2371 | PAYLOAD | 16.98 | 7.56 | LOW |
| 01 Dec 01:27 UTC | STARLINK-2227 | PAYLOAD | 17.86 | 8.54 | LOW |
| 30 Nov 15:19 UTC | DTC TEST OBJECT B | PAYLOAD | 17.96 | 6.22 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

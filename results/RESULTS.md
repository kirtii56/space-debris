# Results

Latest run: **2026-10-26 09:17 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,585 |
| Debris fragments | 2,676 |
| Payloads | 15,904 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 8 |
| Closest ISS approach | 7.18 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1980 | 298 – 3140 | 98.9 |
| Cosmos 2251 (2009 collision) | 584 | 344 – 1606 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 468 – 1318 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 3 | 222 – 431 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,675 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.97 |
| Homogeneity | 0.98 |
| Completeness | 0.91 |
| Left as noise | 1% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 3 |
| Cosmos 2251 (2009 collision) | 0 | 578 | 0 | 6 |
| Fengyun-1C (2007 ASAT test) | 1954 | 0 | 0 | 26 |
| Iridium 33 (2009 collision) | 0 | 0 | 104 | 4 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 26 Oct 09:26 UTC | STARLINK-1316 | PAYLOAD | 7.18 | 9.87 | LOW |
| 27 Oct 07:50 UTC | AEROCUBE 16A | PAYLOAD | 8.22 | 0.53 | LOW |
| 26 Oct 19:38 UTC | STARLINK-1470 | PAYLOAD | 8.23 | 11.9 | LOW |
| 27 Oct 08:36 UTC | AEROCUBE 16A | PAYLOAD | 8.71 | 0.53 | LOW |
| 26 Oct 20:25 UTC | STARLINK-1470 | PAYLOAD | 13.61 | 11.9 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

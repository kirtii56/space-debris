# Results

Latest run: **2026-11-09 11:59 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,557 |
| Debris fragments | 2,671 |
| Payloads | 15,881 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 17 |
| Closest ISS approach | 7.68 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1978 | 292 – 3134 | 98.9 |
| Cosmos 2251 (2009 collision) | 582 | 323 – 1606 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 463 – 1317 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 312 – 431 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,670 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.96 |
| Homogeneity | 0.98 |
| Completeness | 0.90 |
| Left as noise | 2% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 2 |
| Cosmos 2251 (2009 collision) | 0 | 577 | 0 | 5 |
| Fengyun-1C (2007 ASAT test) | 1949 | 0 | 0 | 29 |
| Iridium 33 (2009 collision) | 0 | 0 | 100 | 8 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 10 Nov 04:35 UTC | WREN-1 | PAYLOAD | 7.68 | 12.12 | LOW |
| 09 Nov 22:17 UTC | STARLINK-1553 | PAYLOAD | 8.59 | 7.56 | LOW |
| 10 Nov 11:24 UTC | NORBI | PAYLOAD | 13.86 | 8.12 | LOW |
| 10 Nov 05:22 UTC | WREN-1 | PAYLOAD | 14.39 | 12.11 | LOW |
| 09 Nov 21:30 UTC | STARLINK-1553 | PAYLOAD | 16.07 | 7.54 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

# Results

Latest run: **2026-12-07 14:01 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,481 |
| Debris fragments | 2,680 |
| Payloads | 15,797 |
| Rocket bodies | 4 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 20 |
| Closest ISS approach | 7.69 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1990 | 262 – 3105 | 98.9 |
| Cosmos 2251 (2009 collision) | 581 | 374 – 1607 | 74.0 |
| Iridium 33 (2009 collision) | 107 | 452 – 1316 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 2 | 299 – 429 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,680 |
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
| Fengyun-1C (2007 ASAT test) | 1957 | 0 | 0 | 33 |
| Iridium 33 (2009 collision) | 0 | 0 | 100 | 7 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 07 Dec 19:02 UTC | BRO-5 | PAYLOAD | 7.69 | 12.16 | LOW |
| 08 Dec 01:16 UTC | FLOCK 4BE-28 | PAYLOAD | 9.29 | 11.12 | LOW |
| 08 Dec 02:36 UTC | STARLINK-2334 | PAYLOAD | 9.55 | 10.34 | LOW |
| 07 Dec 22:10 UTC | 2023-117F | PAYLOAD | 13.24 | 11.1 | LOW |
| 08 Dec 00:25 UTC | NEMO-HD | PAYLOAD | 14.04 | 12.95 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

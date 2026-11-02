# Results

Latest run: **2026-11-02 11:36 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,574 |
| Debris fragments | 2,673 |
| Payloads | 15,896 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 36 |
| Closest ISS approach | 0.01 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1977 | 266 – 3137 | 98.9 |
| Cosmos 2251 (2009 collision) | 584 | 344 – 1606 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 464 – 1318 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 3 | 184 – 432 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,672 |
| Clusters found / true events | 3 / 4 |
| Adjusted Rand index (1 = perfect) | 0.97 |
| Homogeneity | 0.98 |
| Completeness | 0.90 |
| Left as noise | 2% |

![DBSCAN clusters](results/debris_clusters.png)

**Which cluster matched which event**

| True event | cluster 0 | cluster 1 | cluster 2 | noise |
|---|---|---|---|---|
| Cosmos 1408 (2021 ASAT test) | 0 | 0 | 0 | 3 |
| Cosmos 2251 (2009 collision) | 0 | 578 | 0 | 6 |
| Fengyun-1C (2007 ASAT test) | 1950 | 0 | 0 | 27 |
| Iridium 33 (2009 collision) | 0 | 0 | 104 | 4 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 02 Nov 13:02 UTC | PROGRESS-MS 34 | PAYLOAD | 0.01 | 0.0 | HIGH |
| 02 Nov 14:35 UTC | PROGRESS-MS 34 | PAYLOAD | 0.01 | 0.0 | HIGH |
| 02 Nov 16:08 UTC | PROGRESS-MS 34 | PAYLOAD | 0.01 | 0.0 | HIGH |
| 02 Nov 17:41 UTC | PROGRESS-MS 34 | PAYLOAD | 0.01 | 0.0 | HIGH |
| 02 Nov 19:14 UTC | PROGRESS-MS 34 | PAYLOAD | 0.01 | 0.0 | HIGH |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

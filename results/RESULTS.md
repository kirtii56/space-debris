# Results

Latest run: **2026-10-30 15:33 UTC**, using live CelesTrak data. Refreshed automatically every week by GitHub Actions.

| Measure | Value |
|---|---|
| Objects tracked | 18,577 |
| Debris fragments | 2,674 |
| Payloads | 15,898 |
| Rocket bodies | 5 |
| Share in low Earth orbit | 96% |
| ISS close approaches under 25 km (next 24 h) | 14 |
| Closest ISS approach | 9.12 km |

![Objects per altitude band](results/altitude_density.png)

**Breakup events in the catalogue**

| Breakup event | Fragments still tracked | Altitude range (km) | Avg inclination (°) |
|---|---|---|---|
| Fengyun-1C (2007 ASAT test) | 1979 | 295 – 3139 | 98.9 |
| Cosmos 2251 (2009 collision) | 583 | 344 – 1606 | 74.0 |
| Iridium 33 (2009 collision) | 108 | 466 – 1318 | 86.3 |
| Cosmos 1408 (2021 ASAT test) | 3 | 205 – 432 | 82.6 |

**DBSCAN breakup clustering** (the model is never told which event a fragment came from)

| Metric | Value |
|---|---|
| Fragments clustered | 2,673 |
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
| Cosmos 2251 (2009 collision) | 0 | 577 | 0 | 6 |
| Fengyun-1C (2007 ASAT test) | 1952 | 0 | 0 | 27 |
| Iridium 33 (2009 collision) | 0 | 0 | 104 | 4 |

**Closest approaches to the ISS**

| Closest approach | Object | Type | Miss (km) | Rel. speed (km/s) | Risk |
|---|---|---|---|---|---|
| 31 Oct 04:38 UTC | GHOST-4 | PAYLOAD | 9.12 | 12.44 | LOW |
| 31 Oct 03:12 UTC | STARLINK-1549 | PAYLOAD | 14.24 | 8.68 | LOW |
| 31 Oct 14:36 UTC | JILIN-1 04 | PAYLOAD | 16.16 | 10.01 | LOW |
| 31 Oct 05:25 UTC | GHOST-4 | PAYLOAD | 17.33 | 12.43 | LOW |
| 31 Oct 04:49 UTC | STARLINK-2107 | PAYLOAD | 18.78 | 10.49 | LOW |

Full list: [results/iss_close_approaches.csv](results/iss_close_approaches.csv)

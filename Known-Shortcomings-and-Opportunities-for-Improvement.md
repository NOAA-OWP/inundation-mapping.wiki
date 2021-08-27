This page lists some, but not all, of the known issues and opportunities for HAND improvement.

## Known Shortcomings

#### Inability of HAND-Derived FIMs to Overtop Catchment Boundaries
This issue is being addressed by another NWC project (Disaster Supplemental), which seeks to use a Generalized Mainstem Solution (GMS). GMS is similar to the multi-extent configuration used in Cahaba, but with added complexity. This project is a fork of the Cahaba repository and is named [fim_4](https://github.com/NOAA-OWP/fim_4). The GMS solution is expected to be integrated into Cahaba in early 2022.

#### Synthetic Rating Curves (SRCs)
SRCs are used to interpolate a stage from a discharge value. There are several known shortcomings associated with the 10m HAND-derived SRCs, including a tendency to overpredict stage at low flows. To combat this issue, there is an ongoing effort within Cahaba to estimate and represent bathymetry in the SRCs.

## Opportunities for Improvement

#### LiDAR Testing
Future Cahaba work seeks to experiment with HAND production using LiDAR, where available. LiDAR testing will likely begin in late 2021 or early 2022.

#### Code Optimization
In general, the Cahaba codebase is modular and relatively computationally efficient. But there is always room for improvement. Furthermore, with an eye towards future LiDAR development, we expect that some of the existing Cahaba code will need to be refactored to handle the larger LiDAR datasets.


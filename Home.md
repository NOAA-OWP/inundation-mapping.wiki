# About Cahaba
Cahaba is a growing software repository designed to generate Height Above Nearest Drainage (HAND) grids and synthetic rating curves (SRCs) for use in flood inundation mapping (FIM). Cahaba techniques use and build upon established hydrologic conditioning principles (refer to credits section in [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md)). 

The Cahaba development project began in early 2020, emphasizing a shift in the HAND dataset production software to use open-source tools and associated software. Core Cahaba development occurs within the NOAA National Water Center, but all are welcome to collaborate. Cahaba is maintained by a small team of hydrologists, geographers, and software engineers.


***


# Cahaba Quick Facts
### Processing Resolution
Cahaba is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
While it is possible to produce HAND data for varying HUC sizes (e.g. HUC4, HUC6, etc.), the Cahaba project performs its processing at the HUC8 scale. All posted Cahaba outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### Extent Configurations
Cahaba supports a "full-resolution" (FR) and "main-stem" (MS) configurations. The FR configuration mostly aligns with the National Water Model stream network. The MS configuration mostly aligns with the National Water Model stream segments downstream of official Advanced Hydrologic Prediction Service (AHPS) sites.

The development of multiple configurations is a workaround for a well-documented issue observed in a FR-only HAND grid, where generated FIMs tend to underpredict inundation in main-stem rivers. This specific type of underprediction results from FIM restriction at HAND catchment boundaries.

### Source Data
Cahaba data sources include the NHDPlus HR, the National Water Model (NWM), the Advanced Hydrologic Prediction Service (AHPS), the National Levee Database (NLD), the USGS Watershed Boundary Dataset (WBD), and other ancillary datasets.

### Accuracy
Generally, the Cahaba HAND is a "high-flow" model, meaning it performs better at higher flows (CSI ~0.65) than at lower flows (CSI ~0.46). Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Cahaba HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Cahaba team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

### Versioning
The Cahaba project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/cahaba/releases). 

### Getting Involved
Please refer to the Cahaba [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md) for details on getting involved.

***

# Known Shortcomings and Opportunities for Improvement

This section lists some, but not all, of the known issues and opportunities for HAND improvement.

### Inability of HAND-Derived FIMs to Overtop Catchment Boundaries
This issue is being addressed by another NWC project (Disaster Supplemental), which seeks to use a Generalized Mainstem Solution (GMS). GMS is similar to the multi-extent configuration used in Cahaba, but with added complexity. This project is a fork of the Cahaba repository and is named [fim_4](https://github.com/NOAA-OWP/fim_4). The GMS solution is expected to be integrated into Cahaba in early 2022.

### Synthetic Rating Curves (SRCs)
SRCs are used to interpolate a stage from a discharge value. There are several known shortcomings associated with the 10m HAND-derived SRCs, including a tendency to overpredict stage at low flows. To combat this issue, there is an ongoing effort within Cahaba to estimate and represent bathymetry in the SRCs.

### LiDAR Testing
Future Cahaba work seeks to experiment with HAND production using LiDAR, where available. LiDAR testing will likely begin in late 2021 or early 2022.

### Code Optimization
In general, the Cahaba codebase is modular and relatively computationally efficient. But there is always room for improvement. Furthermore, with an eye towards future LiDAR development, we expect that some of the existing Cahaba code will need to be refactored to handle the larger LiDAR datasets.


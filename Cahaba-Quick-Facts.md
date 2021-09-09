### Processing Resolution
Cahaba is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
While it is possible to produce HAND data for varying HUC sizes (e.g. HUC4, HUC6, etc.), the Cahaba project performs its processing at the HUC8 scale. All posted Cahaba outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### Extent Configurations
Cahaba supports a "full-resolution" (FR) and "mainstem" (MS) configurations. The FR configuration mostly aligns with the National Water Model stream network. The MS configuration mostly aligns with the National Water Model stream segments downstream of official Advanced Hydrologic Prediction Service (AHPS) sites.

The development of multiple configurations is a workaround for a well-documented issue observed in a FR-only HAND grid, where generated FIMs tend to underpredict inundation in main-stem rivers. This specific type of underprediction results from FIM restriction at HAND catchment boundaries.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132707878-fd9145d2-b837-4c7b-89ea-4f9191c42bff.png width="600">
</p>

<p align="center">
    <em> Example of MS (left) and FR (right) configurations for HUC 12090301.<em>
</p>

### Source Data
Cahaba data sources include the NHDPlus HR, the National Water Model (NWM), the Advanced Hydrologic Prediction Service (AHPS), the National Levee Database (NLD), the USGS Watershed Boundary Dataset (WBD), and other ancillary datasets.

Refer to the [Evaluating HAND Performance page](https://github.com/NOAA-OWP/cahaba/wiki/Evaluating-HAND-Performance) for more information.

### Accuracy
Generally, the Cahaba HAND is a "high-flow" model, meaning it performs better at higher flows (CSI ~0.65) than at lower flows (CSI ~0.46). Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Cahaba HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Cahaba team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

Refer to the [Input Data Dictionary](https://github.com/NOAA-OWP/cahaba/wiki/Input-Data-Dictionary) for more information.

### Current Treatment of Bathymetry

### Versioning
The Cahaba project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/cahaba/releases). 

### Getting Involved
Please refer to the Cahaba [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md) for details on getting involved.

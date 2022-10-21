### Processing Resolution
Inundation Mapping is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
Inundation Mapping performs its processing at the HUC8 scale. All posted Inundation Mapping outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### Extent Configurations
Inundation Mapping supports "full-resolution" (FR) and "mainstem" (MS) configurations. The FR configuration mostly aligns with the National Water Model stream network. The MS configuration mostly aligns with the National Water Model stream segments downstream of official Advanced Hydrologic Prediction Service (AHPS) sites.

The development of multiple configurations is a workaround for a well-documented issue observed in a FR-only HAND grid, where generated FIMs tend to underpredict inundation in main-stem rivers. This specific type of underprediction results from FIM restriction at HAND catchment boundaries.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132707878-fd9145d2-b837-4c7b-89ea-4f9191c42bff.png width="600">
</p>

<p align="center">
    <em> Example of MS (left) and FR (right) configurations for HUC 12090301.<em>
</p>

### Source Data
Inundation Mapping data sources include the NHDPlus HR, the National Water Model (NWM), the Advanced Hydrologic Prediction Service (AHPS), the National Levee Database (NLD), the USGS Watershed Boundary Dataset (WBD), and other ancillary datasets.

See [Input Data Dictionary](https://github.com/NOAA-OWP/cahaba/wiki/Input-Data-Dictionary) for more information.

### Accuracy
Generally, the Inundation Mapping HAND is a "high-flow" model, meaning it performs better at higher flows than at lower flows. Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Inundation Mapping HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Inundation Mapping team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

See [Evaluating HAND Performance](https://github.com/NOAA-OWP/cahaba/wiki/Evaluating-HAND-Performance) for more information.

### Estimating Bathymetry
The 3DEP 10-meter terrain does not account for bathymetry because, in most instances, the elevation along streams reflects a water surface elevation at the time the DEM was captured, not the channel bottom. This means that the drainage elevation or 0 values in the HAND grid do not represent the elevation of the channel bottom. To compensate for the limited availability of observed bathymetry elevation data across the country, Cahaba uses a [Bathymetry Adjusted Rating Curve (BARC)](https://github.com/NOAA-OWP/cahaba/wiki/Synthetic-Rating-Curve-Enhancements#estimating-bathymetry) routine to estimate the unaccounted for channel volume for each stream segment (mainstem configuration only). 

See [Synthetic Rating Curves Enhancements](https://github.com/NOAA-OWP/cahaba/wiki/Synthetic-Rating-Curve-Enhancements) for more information.

### Versioning
The Inundation Mapping project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/cahaba/releases). 

### Getting Involved
Please refer to the Inundation Mapping [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md) for details on getting involved.

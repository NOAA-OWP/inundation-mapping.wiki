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

See [Input Data Dictionary](https://github.com/NOAA-OWP/cahaba/wiki/Input-Data-Dictionary) for more information.

### Accuracy
Generally, the Cahaba HAND is a "high-flow" model, meaning it performs better at higher flows (CSI ~0.65) than at lower flows (CSI ~0.46). Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Cahaba HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Cahaba team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

See [Evaluating HAND Performance](https://github.com/NOAA-OWP/cahaba/wiki/Evaluating-HAND-Performance) for more information.

### Estimating Bathymetry
The 3DEP 10-meter terrain does not account for bathymetry because, in most instances, the elevation along streams reflects a water surface elevation at the time the DEM was captured, not the channel bottom. This means that the drainage elevation or 0 values in the HAND grid do not represent the elevation of the channel bottom. As a result, HAND-derived FIMs have a tendency to overestimate extent during smaller or moderate flood events. 

<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/132716994-1cce9d3b-bbcb-4e75-af0e-3d3f10b257b0.png width="600">
</p>

<p align="center">
    <em> Channel cross section view with "missing" bathymetry.<em>
</p>

To compensate for the limited availability of observed bathymetry elevation data across the country, Cahaba uses a Bathymetry Adjusted Rating Curve (BARC) routine to estimate the unaccounted for cross sectional area in each flow line (mainstem configuration only). This routine relies on external estimates of bankfull geometry attributes for each flowline in the NWM/NHDPlus network. There are numerous published datasets that use linear regression models relating independent variables (e.g. drainage area) to the dependent variables of bankfull width, depth, and cross-sectional area. To date, the Cahaba team has tested two versions of regression-derived bankfull geometry: [Bieger et al. (2015)](https://onlinelibrary.wiley.com/doi/pdf/10.1111/jawr.12282) and [Blackburn-Lynch et al. (2017)](https://onlinelibrary.wiley.com/doi/abs/10.1111/1752-1688.12540). The BARC routine ingests these data, performs a lookup to identify the bankfull stage in the synthetic rating curve, and then calculates the difference between the regression-based cross-section area and the HAND-derived synthetic rating curve cross-section area value at each flowline. The resulting "missing" cross-section area is then added back into the synthetic rating curve and a new discharge value is calculated via Manning's equation.

There are numerous shortcomings with this approach, including but not limited to: variable accuracy in the linear regression models, uncertainty and inaccuracy within the "bankfull" lookup process in the synthetic rating curves, and errors related to flowline thalweg pixel elevation "burn-in" (artifact of the Cahaba HAND hydroconditioning process).

### Versioning
The Cahaba project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/cahaba/releases). 

### Getting Involved
Please refer to the Cahaba [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md) for details on getting involved.

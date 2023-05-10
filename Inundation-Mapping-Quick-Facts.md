### Processing Resolution
Inundation Mapping is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
Inundation Mapping performs its processing at the HUC8 scale. All posted Inundation Mapping outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### GMS Routine
FIM4 supports a single configuration built from “Generalized Main Stem” (GMS) and “Branch Zero” (BZ) composite. The FR configuration mostly aligns with the National Water Model stream network. GMS is a technique to generate multiple hand models for a single watershed, and allows for layered inundation with consistent coverage increase.
The development of FIM4 is a workaround for a well-documented issue observed in the FIM3 HAND grid, where generated FIMs failed to perform across HUC8 boundaries.

### Source Data
Inundation Mapping data sources include the NHDPlus HR, the National Water Model (NWM), the Advanced Hydrologic Prediction Service (AHPS), the National Levee Database (NLD), the USGS Watershed Boundary Dataset (WBD), and other ancillary datasets.

See [Input Data Dictionary](https://github.com/NOAA-OWP/cahaba/wiki/FIM4-Input-Data-Dictionary) for more information.

### Accuracy
Generally, the Inundation Mapping HAND is a "high-flow" model, meaning it performs better at higher flows than at lower flows. Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Inundation Mapping HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Inundation Mapping team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

See [Evaluating HAND Performance](https://github.com/NOAA-OWP/cahaba/wiki/FIM4-Evaluating-HAND-Performance) for more information.

### Versioning
The Inundation Mapping project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/inundation-mapping/releases). 

### Getting Involved
Please refer to the Inundation Mapping [README](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/README.md) for details on getting involved.

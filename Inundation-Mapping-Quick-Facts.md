### Processing Resolution
Inundation Mapping is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
Inundation Mapping performs its processing at the HUC8 scale. All posted Inundation Mapping outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### Generalized Main Stem (GMS)

The GMS configuration derives Level Path Branches via an algorithm the starts at the highest stream order, concatenating back to the 3, and calling that collection a branch. A detailed explanation from the authors can be found [here.](https://ui.adsabs.harvard.edu/abs/2021AGUFM.H55U0980A/abstract)
The GMS selection routine takes place in the file [derive_level_paths.py](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/src/gms/derive_level_paths.py).

### Branch Zero

Branch Zero is created alongside GMS and can be used to supplement the output of GMS.

<p align="center">
    <img src=https://user-images.githubusercontent.com/97476664/198391052-aa944084-0872-4bdd-bd3c-772546285b1e.png width="1000">
</p>

<p align="center">
    <em>Figure 1: Visualization of the change in coverage between GMS and Branch Zero.  <em>
</p>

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

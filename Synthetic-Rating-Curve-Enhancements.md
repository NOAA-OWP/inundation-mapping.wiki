In order to derive spatially-explicit inundation outputs, Inundation Mapping uses synthetically derived rating curves to relate a reach's provided input flow value to its corresponding HAND stage value. Synthetic rating curves (SRC) are calculated using the HAND terrain data to compute channel/floodplain geometry including reach-averaged variables for wetted perimeter, hydraulic radius, and cross-section area. Next, Manning's equation is calculated at 0.5ft intervals to derive a reach-averaged SRC for every unique flowline.

There are numerous known biases and shortcomings with the baseline SRC generation in Inundation Mapping including unaccounted for bathymetry volume, simplified Manning's roughness application, and terrain hydroconditioning artifacts. The following Inundation Mapping SRC post-processing modules attempt to correct or compensate for some of these known issues.

### Estimating Bathymetry
The 3DEP 10-meter terrain does not account for bathymetry because, in most instances, the elevation along streams reflects a water surface elevation at the time the DEM was captured, not the channel bottom. This means that the drainage elevation, or 0 values, in the HAND grid do not represent the elevation of the channel bottom. As a result, HAND-derived FIMs have a tendency to overestimate extent during smaller or moderate flood events. 

<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/132716994-1cce9d3b-bbcb-4e75-af0e-3d3f10b257b0.png width="600">
</p>

<p align="center">
    <em> Channel cross section view with "missing" bathymetry.<em>
</p>

To compensate for the limited availability of observed bathymetry elevation data across the country, Inundation Mapping uses a Bathymetry Adjusted Rating Curve (BARC) routine to estimate the missing cross sectional area in each flow line (mainstem configuration only). This routine relies on external estimates of bankfull geometry attributes for each flowline in the NWM/NHDPlus network. There are numerous published datasets that use regression models relating independent variables (e.g. drainage area) to the dependent variables of bankfull width, depth, and cross-sectional area. To date, the Inundation Mapping team has tested two versions of regression-derived bankfull geometry: [Bieger et al. (2015)](https://onlinelibrary.wiley.com/doi/pdf/10.1111/jawr.12282) and [Blackburn-Lynch et al. (2017)](https://onlinelibrary.wiley.com/doi/abs/10.1111/1752-1688.12540).

The BARC workflow is as follows:
1. Ingests the precomputed channel bankfull geometry data (regression-derived channel topwidth and cross-sectional area)
2. Performs a lookup to identify the bankfull stage in the synthetic rating curve using the topwidth variable
3. Calculates the difference between the regression-based cross-section area and the HAND-derived synthetic rating curve cross-section area value at each flowline
4. The resulting "missing" cross-section area is then added back into the synthetic rating curve and a new discharge value is calculated via Manning's equation

There are numerous shortcomings with this approach, including but not limited to: variable accuracy in the linear regression models, uncertainty and inaccuracy within the bankfull topwidth lookup process in the synthetic rating curves, and errors related to flowline thalweg elevation conditioning (DEM "burn-in" notch --> artifact of the Inundation Mapping hydroconditioning process).

* Inputs: csv file containing list of feature_ids and bankfull channel geometry attributes for topwidth and cross-section area
* Outputs: new SRC attributes for cross-section area, hydraulic radius, and newly calculated discharge (recomputed Manning's equation)

### Bankfull Identification
To further refine the characterization of in-channel vs. overbank hydraulic processes, it is essential to differentiate the channel geometry vs. the overbank/floodplain geometry. Therefore, we need to estimate the bankfull stage for each individual synthetic rating curve (SRC) produced by HAND. Bankfull discharge is defined as the flow that just fills the channel (reach-averaged channel in HAND) to the tops of the banks where additional flow would begin to inundate the overbank/floodplain area.

The bankfull identification workflow performs the following: 
1. Ingests a user provided bankfull discharge input file (flow value per feature_id)
2. Performs a lookup process to find the closest matching flow value in each SRC and attributes the located SRC flow entry as the bankfull stage
3. Calculate a channel vs. overbank ratio value using the HAND derived volume and hydraulic radius attributes using the bankfull geometry identified in the previous step
<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/139682433-fec474ab-d947-4e41-b56d-8d61fd0a8094.png width="700">
</p>

<p align="center">
    <em> Rating curve plot with bankfull stage identified (left) and calculated channel ratio curve using volume and hydraulic radius attributes (right).<em>
</p>

A known shortcoming with this approach is the use of a modeled recurrence flow dataset. The current default bankfull flow dataset from the NWM v2 retrospective simulation (1.5yr recurrence flow) has variable accuracy when it comes to representing the max flow that can be conveyed within the terrain defined channel geometry.

* Inputs: csv file containing list of feature_ids and corresponding bankfull discharge in cubic meters per second (e.g. NWM recurrence flows)
* Outputs: new SRC attributes including the channel vs. overbank ratio

### Variable/Composite Roughness
Historically, Inundation Mapping has relied on a single Manning’s n (roughness) value that is applied to all stage values within a synthetic rating curve. This configuration forces the user to select a single roughness value that will perform best for a specific type of flood event (e.g. 100yr-500yr flood). Enhancements to the SRC workflow now allow for variable Manning’s n values in an effort to better represent in-channel vs. overbank roughness characterizations. The goal of this enhancement is to bolster the model skill for a wider range of flood magnitudes (e.g. action, minor, moderate, and major flood thresholds) rather than optimize for a single flood magnitude.

The composite roughness workflow is as follows:
1. Ingest a user provided file containing channel and overbank roughness values for each NWM feature
2. Calculate a composite roughness values for each SRC stage using the channel vs. overbank ratio calculated in the bankfull identification module
3. Calculate discharge via Manning's equation with the new composite roughness value 
<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/139719328-1dbadc93-678e-4166-9a38-9dc4a363e583.png width="500">
</p>

<p align="center">
    <em> Rating curve plot with single value roughness (blue) vs. composite roughness ranging from 0.06 to 0.11 (orange).<em>
</p>

A known shortcoming with this approach is the use of a global in-channel and overbank roughness value rather than physically based and spatially explicit characterizations (e.g. using a land class database to compute a composite roughness at each stage interval). Initial tests using more spatially explicit roughness calculations were unable to outperform the global composite roughness approach with the evaluation framework currently available.

* Inputs: csv file containing list of feature_ids, in-channel roughness, and overbank roughness values
* Outputs: new SRC attributes including composite roughness (Manning's n) and newly calculated discharge (recomputed Manning's equation)


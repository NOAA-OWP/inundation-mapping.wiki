In order to derive spatially-explicit inundation outputs, Inundation Mapping uses synthetically derived rating curves to relate an input flow value to its corresponding HAND stage value for a given reach. Synthetic rating curves (SRC) are calculated using the HAND terrain data to compute channel/floodplain geometry including reach-averaged variables for wetted perimeter, hydraulic radius, and cross-section area. Next, Manning's equation is calculated at 0.5ft intervals to derive a reach-averaged SRC for every unique flowline.

There are numerous known biases and shortcomings with the baseline SRC generation in Inundation Mapping including unaccounted for bathymetry volume, simplified Manning's roughness application, and terrain hydroconditioning artifacts. The following Inundation Mapping SRC post-processing modules attempt to correct or compensate for some of these known issues.

## Estimating Bathymetry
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

## Bankfull Identification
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

## Variable/Composite Roughness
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

## Adjusting/Optimizing SRC Roughness Coefficient
The `Inundation Mapping` SRC optimization processes modifies the default HAND-derived synthetic rating curves by recomputing the Manning’s roughness coefficient at discrete locations. This process requires “benchmark” or “truth” data such as measured rating curves or point data indicating flood inundation extents. The goal of this process is to adjust the SRC discharge-stage pairs to more closely align with the input observations, thus yielding more accurate interpolations of stage with a given discharge value and ultimately more accurate inundation mapping

### USGS Rating Curve Data
The United States Geological Survey maintains a [database of rating cuves](https://waterdata.usgs.gov/nwis) (stage vs. discharge) for 9,000+ gage locations across the country. These site-specific rating curves, based on measurements and observations, can be used to improve the accuracy of the default HAND synthetic rating curves. We have developed a workflow to link the database of USGS rating curves with the `Inundation Mapping` HAND attributes (i.e. crosswalk USGS gage locations to the corresponding FIM HydroID catchment and HAND value). The following steps summarize the workflow applied in `src/src_adjust_usgs_rating.py`:
1. Read in USGS rating curve dataset from csv (created by `tools/rating_curve_get_usgs_curves.py`) and convert water surface elevation (NAVD88 elevation) from feet to meters
2. Read in the aggregate USGS elevation crosswalk table from the HUC fim directory (csv files produced in `src/usgs_gage_crosswalk.py`) - this contains the DEM elevation for the thalweg pixel nearest to the USGS gage location
3. Calculate the HAND value at each USGS gage location using the USGS WSE values (USGS HAND = USGS water surface elevation - DEM elevation at the channel thalweg)
4. Ingest the NWM recurrence flows csv file (2yr, 5yr, 10yr, 25yr, 50yr and 100yr intervals) and convert discharge from cms to cfs
5. Perform a lookup to find the closest matching SRC discharge value to each NWM recurrence flow values
6. Create a pandas dataframe with crosswalked USGS flow and NWM recurrence flow and assign metadata attributes
7. Log any significant anomalies (e.g. large variances or negative HAND values) between the NWM flow value and closest USGS rating flow

After generating the crosswalked rating curve dataframe, the SRC adjustments (optimized roughness coefficient and discharge) are computed - see _Adjusting the Synthetic Rating Curves_ section below.

* Inputs: USGS rating curve dataset (csv), NWM flow recurrence interval dataset (csv), and FIM output directory/files
* Outputs: dataframe containing 'location_id','hydroid','feature_id','huc','hand','discharge_cms','nwm_recur_flow_cms','nwm_recur','layer'

<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/156260615-206bdbc1-6e9a-4c0b-8ed8-bc013ffcfec4.png width="900">
</p>

<p align="center">
    <em> Conceptual figure showing a USGS gage rating curve (left) sampled at discrete flow recurrence intervals and the resulting adjusted SRC (right).<em>
</p>

### Benchmark FIM Spatial Data
Detailed hydrologic and hydraulic modeling studies provide another source of “truth” data that can be used to inform the `Inundation Mapping` SRCs. The [NWS AHPS Inundation Mapping Program](https://water.weather.gov/ahps/inundation.php) and the [USGS Flood Inundation Mapping Program](https://www.usgs.gov/mission-areas/water-resources/science/flood-inundation-mapping-fim-program) both provide highly detailed flood inundation map libraries for ~200 locations across the country. These datasets provide a flood inundation spatial boundary associated with a specific discharge. We processed the inundation polygons into a boundary node point layer for each location and each unique discharge value (typically the NWS action, minor, moderate, and major flood thresholds). The point dataset provides a means to sample the corresponding HAND elevation to reproduce the desired water surface elevation using each catchment’s SRC. The following steps summarize this database creation workflow applied in `src/src_adjust_spatial_obs.py`:
1. Ingest the user provided points layer and define the coordinate reference system
2. Perform a spatial join between the point layer and HUC watershed boundary polygons
3. Define the relevant HUC file paths to hydroTable.csv, HAND raster, catchments raster, and synthetic rating curve JSON.
4. Clip the points dataframe to the huc catchments polygons
5. Use the point geometry to perform point raster value attribution (i.e. compute the HAND catchment raster pixel values associated with each point)
6. Check that there are valid observations for each HUC/catchment and output a pandas dataframe to pass to update_rating_curve
7. Log any data anomalies or discrepancies

Upon generating the crosswalked rating curve dataframe, the SRC adjustments (modified  roughness coefficient and discharge) are computed via Manning’s equation - see _Adjusting the Synthetic Rating Curves_ section below. Note that this spatial dataset aims to provide the framework for additional “observation” data streams in the future (e.g. field reports of FIM extent reported during/after an event).

* Inputs: .gpkg layer containing observed/truth FIM extent points and associated flow value, HUC polygon boundaries, and FIM output directory/files
* Outputs: dataframe containing "hydroid", "flow", "submitter", "coll_time", "flow_unit", "layer", and median "HAND" value

<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/156260754-2cf05523-236e-4c08-bddc-c7ff8a1c5bab.png width="700">
</p>

<p align="center">
    <em> Conceptual example of converting a flood extent boundary polygon (left) into a point database with attribute data (right).<em>
</p>

### Adjusting the Synthetic Rating Curves
After creating the dataframe of benchmark water surface elevation and associated discharge, the SRCs are recomputed using the workflow below. The current approach to adjusting SRCs relies on a newly calculated roughness coefficient. Note that the adjusted roughness value is a constant value (constant for all stage values within a given hydroID SRC), and the adjusted value replaces any previous roughness values stored in the `hydroTable.csv`.

`src_roughness_optimization.py` workflow:
1. Read in each HUC `hydroTable.csv`
2. Loop through the user provided benchmark database (HAND value and discharge) and locate the corresponding SRC geometry variables (i.e. cross section area, slope, wetted perimeter) for the closest matching stage value
3. Calculate a new `hydroid_ManningN` variable for each unique input observation using Manning's equation
4. Create a dataframe to check for erroneous/anomalous roughness coefficient values and log results
5. Calculate a median `hydroid_ManningN` to address cases with multiple benchmark entries for a single HydroID catchment 
6. Calculate a median `featureid_ManningN` value per NWM feature_id (propagates the new roughness coefficient to adjoining HydroIDs that share a feature_id)
7. Create HydroID flowline attributes to traverse the flow network and account for tributaries and water body junctions 
8. Calculate a `group_ManningN` (average roughness coefficient for adjoining hydroids) and apply values downstream to non-calibrated hydroids (constrained to first 10km of downstream flowline distance - user can set this distance as an input arg)
9. Create a variable `adjust_ManningN` by combining the hydroid_ManningN, `featid_ManningN`, and` group_ManningN` variables (prioritize in that order)
10. Rename the original hydroTable variables (e.g. `ManningN` → `default_ManningN`) to allow new calculations to use the primary variable name
11. Merge in previous SRC adjustments (where available) for HydroIDs that do not have a new `adjust_ManningN` value
12. Calculate a modified `discharge_cms` (Manning’s equation) for locations with a valid `adjust_ManningN`
13. Export a new hydroTable.csv and overwrite the previous version
14. Update the catchments polygon .gpkg with joined attribute - `src_calibrated` to identify locations with new roughness coefficient calculations

* Inputs: FIM output directory/files, dataframe containing pre-processed benchmark/truth data 
* Outputs: catchments polygon layer (.gpkg) with appended attributes for SRC adjustments field and updated hydroTable.csv with new/modified attributes

<p align="center">
    <img src=https://user-images.githubusercontent.com/69868854/156260834-a557cb68-9863-46a2-be38-d6799c46115a.png width="700">
</p>

<p align="center">
    <em> Example of pre-calibration (left) and post-calibration (right) agreement rasters using benchmark FIM boundary points to adjust the HAND-derived SRCs.<em>
</p>

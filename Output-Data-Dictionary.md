This page contains descriptions of the Cahaba output data. This page will be updated over time as the Cahaba codebase evolves.

### hydroTable.csv
This file contains HAND-derived variables describing the channel/overbank geometry and corresponding synthetic rating curve attributes for each flowline.

| Variable | Description | Units |
| ------------- | ------------- | ------------- |
| AREASQKM	| Catchment area (HydroID catchment)	| square kilometers |
| barc_on	| Boolean identifying if bathymetry adjustment is applied (True=applied; False=not-applied)	|  |
| BedArea (m2)	| Inundated ground-surface area	| square meters |
| chann_volume_ratio	| Channel (vs. overbank) ratio of the total inundated volume	| unitless |
| discharge_cms	| Calculated discharge from Manning's equation (modified if barc_on or vmann_on = True)	| cubic meters per second |
| feature_id	| Common identifier value for each NWM Flowline	|  |
| HUC	| Unique watershed hydrologic unit code (HUC8)	|  |
| HydraulicRadius (m)	| Inundated hydraulic radius (reach-averaged) (modified if barc_on = True)	| meters |
| HydroID	| Cahaba FIM unique identifier for stream segments/catchments	|  |
| LakeID	| Unique identifier for lake water bodies (values = -999 represent a non-lake segment)	|  |
| LENGTHKM	| Length of HydroID flowline (pixel-to-pixel calculated distance)	| kilometers |
| ManningN	| Manning's roughness (using a composite roughness curve if vmann_on = True)	| unitless |
| NextDownID	| Common identifier of the next downstream NWM Flowline (feature_id)	|  |
| Number of Cells	| Number of HAND cells inundated at a given stage	|  |
| order_	| Strahler stream order value (obtained from USGS NHD Flowline attributes)	|  |
| orig_discharge_cms	| Original calculated discharge from Manning's equation (prior to rating curve modifications)	| cubic meters per second |
| orig_HydraulicRadius (m)	| Original inundated hydraulic radius (reach-averaged) (prior to rating curve modifications)	| meters |
| orig_ManningN	| Default Manning's roughness (FIM3 applies initial value of 0.06 globally)	| unitless |
| orig_Volume (m3)	| Original water-occupied volume (prior to rating curve modifications)	| cubic meters |
| orig_WetArea (m2)	| Original water-occupied cross-section area (reach-averaged) (prior to rating curve modifications)	| square meters |
| SLOPE	| Channel thalweg longitudinal slope	| unitless |
| stage	| River height above the HAND-derived catchment outlet	| meters |
| SurfaceArea (m2)	| Water surface area of inundated cells	| square meters |
| TopWidth (m)	| Reach averaged width of the water surface (inundated area / stream length)	| meters |
| vmann_on	| Boolean identifying if variable/composite roughness is applied (True=applied; False=not applied)	|  |
| Volume (m3)	| Water-occupied volume (modified if barc_on or vmann_on = True)	| cubic meters |
| WetArea (m2)	| Water-occupied cross-section area (reach-averaged) (modified if `barc_on` or `vmann_on` = True)	| square meters |
| WettedPerimeter (m)	| Water-occupied wetted perimeter (reach-averaged)	| meters |

### demDerived_reaches_split_filtered_addedAttributes_crosswalked.gpkg

### gw_catchments_reaches_filtered_addedAttributes_crosswalked.gpkg

### rem_zeroed_masked.tif

### gw_catchments_reaches_filtered_addedAttributes.tif

### demDerived_reaches_split_points.gpkg

### dem_thalwegCond.tif

### flowdir_d8_burned_filled.tif
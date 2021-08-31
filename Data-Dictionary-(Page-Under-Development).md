This page contains descriptions of the necessary Cahaba input data and final output data.

# Input Data

## National Water Model (NWM) Hydrofabric

**Location:**
`/inputs/nwm_hydrofabric/`

**Files:**
* `nwm_catchments.gpkg`: National Water Model 2.1 flowlines, converted to geopackage, with (Brian).
* `nwm_flows.gpkg`: National Water Model 2.1 flowlines, converted to geopackage, with added attribute `name_of_attr` to define mainstem segments.
* `nwm_huc4_intersections.gpkg`:
* `nwm_flows_original.gpkg`:
* `nwm_lakes_fix_geom.gpkg`:
* `nwm_flows_ms_wrds.gpkg`:
* `nwm_headwaters.gpkg`:
* `nwm_catchments_original.gpkg`:
* `nwm_lakes.gpkg`:


## Advanced Hydrologic Prediction Service (AHPS) Sites
**Location:**
`/inputs/ahps_sites/`

**Files:**
* `evaluated_ahps_sites.csv`:
* `ms_segs.csv`:
* `nws_lid_gpkg_edits.txt`:
* `nws_lid.gpkg`:

## National Hydrologic Dataset Plus High Resolution (NHDPlus High-Res) Elevation Rasters
**Location:**
`/inputs/nhdplus_rasters/`

**Files:**
Files are stored by HUC4s (Hydrologic Unit Code 4) in the following structure, where `1234` represents the HUC.
* `HRNHDPlusRasters1234/elev_cm.tif`: An elevation geotiff. Units are centimeters.
* `HRNHDPlusRasters1234/elev_m.tif`: An elevation geotiff. Units are meters.


## Aggregated National Hydrologic Dataset Plus High Resolution (NHDPlus High-Res) Vectors
**Location:**
`/inputs/nhdplus_vectors_aggregate/`

**Files:**
* `agg_nhd_headwaters_adj.gpkg`:
* `agg_nhd_stream_adj.gpkg`:









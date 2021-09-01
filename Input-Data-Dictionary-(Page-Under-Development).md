This page contains descriptions of the necessary Cahaba input data and final output data.

# Input Data

***

## National Water Model (NWM) Hydrofabric

**Location:**
`/inputs/nwm_hydrofabric/`

**Files:**
* `nwm_catchments.gpkg`: National Water Model 2.1 flowlines, converted to geopackage, with (Brian).
* `nwm_flows.gpkg`: National Water Model 2.1 flowlines, converted to geopackage, with added attribute `(Brian)` to define mainstem segments.
* `nwm_huc4_intersections.gpkg`:
* `nwm_flows_original.gpkg`:
* `nwm_lakes_fix_geom.gpkg`:
* `nwm_flows_ms_wrds.gpkg`:
* `nwm_headwaters.gpkg`:
* `nwm_catchments_original.gpkg`:
* `nwm_lakes.gpkg`:


***

## Advanced Hydrologic Prediction Service (AHPS) Sites
**Location:**
`/inputs/ahps_sites/`

**Files:**
* `evaluated_ahps_sites.csv`:
* `ms_segs.csv`:
* `nws_lid_gpkg_edits.txt`:
* `nws_lid.gpkg`:

***

## National Hydrologic Dataset Plus High Resolution (NHDPlus High-Res) Elevation Rasters
**Location:**
`/inputs/nhdplus_rasters/`

**Files:**
Files are stored by HUC4s (Hydrologic Unit Code 4) in the following structure, where `XXXX` represents the HUC.
* `HRNHDPlusRastersXXXX/elev_cm.tif`: An elevation geotiff. Units are centimeters.
* `HRNHDPlusRastersXXXX/elev_m.tif`: An elevation geotiff. Units are meters.

[**Original Data Source**](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)

***

## Aggregated National Hydrologic Dataset Plus High Resolution (NHDPlus High-Res) Vectors
**Location:**
`/inputs/nhdplus_vectors_aggregate/`

**Files:**
* `agg_nhd_headwaters_adj.gpkg`:
* `agg_nhd_stream_adj.gpkg`:

***

## United States Geological Survey (USGS) Gages
**Location:**

**Files:**

***

## National Levee Database (NLD) Vectors
**Location:**
`/inputs/nld_vectors/`

**Files:**
Files are stored by HUC2s (Hydrologic Unit Code 2) in the following structure, where XX represents the HUC.
* `huc2_levee_lines/nld_preprocessed_XX.gpkg`: Geopackages containing HUC2 levee polylines (centerlines + floodwalls + closure structures)
* `/huc2_levee_poly/nld_poly_preprocessed_XX.gpkg`: Geopackages containing HUC2 levee protected area polygons

[**Original Data Source**](https://levees.sec.usace.army.mil/)

***

## United States Geological Survey Coordinate Reference System Information
**Location:** `/inputs/usgs.wkt`

***

## Hydrologic Unit Code (HUC) Lists
This dependency will likely go away.

**Location:** `/inputs/huc_lists`

**Files:**
* `included_huc4.list`: A list of HUC4s allowed for processing.
* `included_huc6_ms.list`: A list of HUC6s allowed for processing in the mainstem (MS) configuration.
* `included_huc6.list`: A list of HUC6s allowed for processing in the full-resolution (FR) configuration.
* `included_huc8_ms.list`: A list of HUC8s allowed for processing in the mainstem (MS) configuration.
* `included_huc8.list`: A list of HUC8s allowed for processing in the full-resolution (FR) configuration.

***

## Watershed Boundary Dataset (WBD)
**Location:** `/inputs/wbd/`

**Files:**
* `nwm_wbd4.csv`:
* `nwm_wbd6.csv`:
* `nwm_wbd8.csv`:
* `WBD_National_GDB.gpkg`:

[**Original Data Source**](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/watershed-boundary-dataset?qt-science_support_page_related_con=4#qt-science_support_page_related_con)



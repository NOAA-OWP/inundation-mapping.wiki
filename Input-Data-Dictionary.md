This page contains descriptions of the Inundation Mapping input data. This page will be updated over time as the Inundation Mapping codebase evolves.

## National Water Model (NWM) Hydrofabric

**Location:**
`/inputs/nwm_hydrofabric/`

**Files:**
* `nwm_catchments.gpkg`: NWM v2.1 catchments, converted to geopackage, with added attribute `mainstem` to define mainstem* catchments.
* `nwm_flows.gpkg`: NWM v2.1 flowlines, converted to geopackage, with added attribute `mainstem` to define mainstem* segments.
* `nwm_lakes.gpkg`: NWM v2.1 lakes, converted to geopackage.

*Inundation Mapping defines mainstem as the catchments and segments that are downstream of official River Forecast Center (FRC) forecasting locations.
***

## National Hydrologic Dataset Plus High Resolution (NHDPlus HR) Elevation Rasters
**Location:**
`/inputs/nhdplus_rasters/`

**Files:**
Files are stored by HUC4s (Hydrologic Unit Code 4) in the following structure, where `XXXX` represents the HUC.
* `HRNHDPlusRastersXXXX/elev_m.tif`: An elevation geotiff. Original NHDPlus HR elevation rasters are projected to `USA_Contiguous_Albers_Equal_Area_Conic_USGS_version` and elevation is converted to meters.

[**Original Data Source**](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)

***

## Aggregated National Hydrologic Dataset Plus High Resolution (NHDPlus HR) Vectors
**Location:**
`/inputs/nhdplus_vectors_aggregate/`

**Files:**
* `agg_nhd_headwaters_adj.gpkg`: Geopackage containing headwater NWS LID (mainstem) sites, HUC intersections, and NWM v2.1 headwater points.
* `agg_nhd_stream_adj.gpkg`: Geopackage containing NHDPlus HR streams subset to medium resolution. Headwater stream segments are split at NWM v2.1 headwater points.

[**Original Data Source**](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)

***

## National Levee Database (NLD) Vectors
**Location:**
`/inputs/nld_vectors/`

**Files:**
Files are stored by HUC2s (Hydrologic Unit Code 2) in the following structure, where `XX` represents the HUC.
* `huc2_levee_lines/nld_preprocessed_XX.gpkg`: Geopackages containing HUC2 levee polylines (centerlines + floodwalls + closure structures)
* `/huc2_levee_poly/nld_poly_preprocessed_XX.gpkg`: Geopackages containing HUC2 levee protected area polygons

[**Original Data Source**](https://levees.sec.usace.army.mil/)

***

## Hydrologic Unit Code (HUC) Lists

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
* `WBD_National_GDB.gpkg`: National Watershed Boundary Dataset converted to geopackage.

[**Original Data Source**](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/watershed-boundary-dataset?qt-science_support_page_related_con=4#qt-science_support_page_related_con)


***

## Ocean and Great Lakes Masking Layers

**Location:**
`/inputs/landsea/`

**Files:**
* `water_polygons_us.gpkg`: Geopackage containing polygon boundaries for oceans and seas.
[Original Data Source](https://osmdata.openstreetmap.de/data/water-polygons.html)
* `gl_water_polygons.gpkg`: Geopackage containing polygon boundaries for the Great Lakes.
[Original Data Source](https://www.glahf.org/data/)


***

## Bathymetry/Channel Bankfull Geometry

**Location:**
`/inputs/bathymetry/`

**Files:**
Three options for input regression-based channel geometry bankfull estimates (channel topwidth, channel depth, and channel cross section area):
* `BANKFULL_CONUS.txt`: Option 1 (Default): Bankfull geometry (NWC derived geometry using the bankfull discharge regression equations from [Bieger (2015)](https://onlinelibrary.wiley.com/doi/abs/10.1111/jawr.12282)) 
* `BANKFULL_CONUS.txt`: Option 2: Wieczorek et al. (2018) bankfull geometry (derived with Bieger (2015) drainage area regression equations) [Original Data Source](https://www.sciencebase.gov/catalog/item/5669a8a4e4b08895842a1d4c)
* `nwm_route_link_geom_BED.csv`: Option 3: NWM RouteLink bankfull geometry (derived with Blackburn-Lynch (2017) regression)


***

## Synthetic Rating Curve Post-processing

**Location:**
`/inputs/rating_curve/`

**Files:**
* `/inputs/rating_curve/variable_roughness/mannings_global_06_011.csv`: Table of Manning's roughness values per NWM feature_id. Includes attributes: "channel_n" and "overbank_n". The current default file incorporates a value of 0.06 (in-channel) and 0.11 (max overbank) when computing a composite roughness curve for each stream segment in the NWM domain.
* `/inputs/rating_curve/variable_roughness/nwm_v2_0_recurr_1_5_cms.csv`: 1.5yr recurrence flow values for all NWM features - obtained from the [NWM v2.0 retrospective simulation](https://registry.opendata.aws/nwm-archive/).
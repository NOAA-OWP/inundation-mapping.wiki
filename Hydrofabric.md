### Background
A [hydrofabric](https://noaa-owp.github.io/hyAggregate/) is an underlying set of data that is used to create a digital representation of a hydrologic model. The Inundation Mapping hydrofabric represents the fundamental components of the flood inundation mapping (FIM) model. The FIM4 Inundation Mapping hydrofabric is derived from the National Hydrography Dataset - High Resolution ([NHDPlusHR]([https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)). These layers include NHDPlusHR-derived streams, NHDPlusHR elevation rasters, the Watershed Boundary Dataset (WBD), NWM v2.1 flowlines, NWM v2.1 catchments, NWM v2.1 lakes, the National Levee Database, USGS gages, RFC forecasting sites (AHPS/NWS), [OpenStreetMap](https://osmdata.openstreetmap.de/data/water-polygons.html) coastal boundaries, and [GLAHF](https://www.glahf.org/data) Great Lakes boundaries.

For more information on these layers, please see the Inundation Mapping [Input Data Dictionary](https://github.com/NOAA-OWP/inundation-mapping/wiki/FIM4-Input-Data-Dictionary).

### Crosswalking Between Different Hydrofabrics
The Inundation Mapping FIM4 model produces synthetic rating curves for each catchment/stream segment but does not generate streamflow data. Catchments in the current implementation of Inundation Mapping must be crosswalked to the National Water Model (NWM) hydrofabric in order to generate predictions (this process occurs towards the end of the HAND production process). Crosswalking is the process by which catchments from one hydrofabric (e.g. Inundation Mapping) are spatially and tabularly related to catchments from another hydrofabric (e.g. NWM).

Currently, the NWM hydrofabric is derived from the National Hydrography Dataset - Medium Resolution, which has a lower stream density than the NHDPlusHR stream network. Because Inundation Mapping uses the NHDPlusHR dataset, the it is necessary for Inundation Mapping to subset the NHDPlusHR to align with the stream network density of the NWM while maintaining the higher resolution geometry required for FIM. More information about the NWM hydrofabric can be found [here](https://ral.ucar.edu/sites/default/files/public/projects/wrf_hydro/technical-description-user-guide/wrf-hydro-v5.1.1-technical-description.pdf). 

### Preprocessing

The following Python scripts can be used to download and preprocess the Inundation Mapping input data to prepare it for HAND production. If you are interested in downloading the final outputs, please see instructions on the [Read Me](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/README.md).

1. `acquire_and_preprocess_inputs.py` - downloads NHDPlusHR rasters/vectors as well as the WBD dataset. 

2. `aggregate_vector_inputs.py` - adds NHD value added attributes (VAA), subsets HR stream density for full resolution and mainstem FIM networks, and aggregates streams and headwater point layers for the NWM v2.1 domain.

3. `preprocess_rasters.py` - Reprojects elevation rasters to `USA_Contiguous_Albers_Equal_Area_Conic_USGS_version`, converts elevation from centimeters to meters, sets grid blocksize and nodata value.

Please note that a sample of these inputs is available on an Amazon S3 Bucket, made available through ESIP. Please refer to the [Read Me](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/README.md) for instructions on how to access.


### Aggregating Vectors

Vector preprocessing is an important step, and the details are subject to change as input data is updated or new versions of Inundation Mapping are released. NWM full resolution (FR) headwater points are derived from the headwaters of the NWM v2.1 flowlines layer. RFC forecasting points are used to define mainstem (MS) headwater points. Tracing downstream from these MS headwater points, MS NWM v2.1 stream and catchment segments are identified and labeled using the `mainstem` attribute in the original layers. In addition to headwater points, stream intersection points are defined for HUC4 and HUC8 boundaries. This is to ensure that incoming streams with headwaters beyond the extent of processing are accounted for in the model. 

The following steps are processed at the HUC4 scale and then aggregated into layers covering the entire NWM v2.1 domain.
* NHD value added attributes are joined to the NHDPlusHR stream layers to provide network traversal information and to filter out coastline and underground conduit features.
* FR headwater points are used to identify NHDPlusHR headwater segments by proximity. These NHDPlusHR headwater segments are traced downstream and subset to provide a FR stream layer with NHDPlusHR geometry and attributes. A similar approach is used to define MS NHDPlusHR segments using RFC forecasting points as headwaters, but like the NWM layers, MS segments are identified in the attributes of the FR layer. 
* FR headwater points, MS headwater points, and HUC intersection points are all aggregated in to a single layer. Headwater point geometries are adjusted to ensure they are on the NHDPlusHR segments.
* In the current release, NHDPlusHR headwater segments are split at the adjusted headwater point using linear referencing. This decision was made because the NHDPlusHR stream segments vary widely in length and this approach prevents mapping further upstream than the NWM v2.1 headwaters. This is why the input vector layers have `adj` in the name. MS headwater segment geometry is not altered since it is a subset of the FR network. 

`agg_nhd_headwaters_adj.gpkg` and `agg_nhd_streams_adj.gpkg` are the aggregated products of the workflow described above and are used as the stream and headwater inputs to the Inundation Mapping HAND workflow.
The Cahaba repository includes functionality to evaluate the performance of HAND-derived FIMs using benchmark data derived from comparisons against FEMA BLE, USGS, and NWS models. This page describes the basic evaluation methodology used in the Cahaba evaluation software.

# Background

Multiple benchmark dataset types and analysis methods allow evaluation of the predictive skill of modeled flood inundation maps (FIMs). The section discusses these benchmark data types and analysis methods in detail.

### Benchmark Data
Evaluation techniques can use event-based or model-based benchmark datasets as appropriate. Some of the event-based benchmark dataset options include, but are not limited to: 

1) Observed high water marks collected after a flood event.
2) Remotely sensed imagery (optical or synthetic aperture radar are commonly used).
3) Post-flood damage reports and claims.
4) Model-based benchmark datasets. Model-based benchmark datasets can include any modeled FIM of a known quality, such as NWS- and USGS-produced HEC-RAS derived maps at river gages, FEMA Base Level Engineering (BLE) maps, and several others.

### Analysis Methods
Multiple methods exist for the evaluation of FIMs. Some of these methods include, but are not limited to: 

1) Spatial comparisons of inundated area between modeled FIM and benchmark FIM.
2) Comparison of depth estimates across space between modeled FIM and benchmark FIM.
3) Comparison of modeled FIM to field-collected high water marks.
4) Comparison of rating curves between FIM model and benchmark models of a known quality.


# Cahaba Implementation
While a full-scale evaluation effort using all of the aforementioned benchmark datasets and analysis methods is possible, the Cahaba repository currently supports Benchmark Data option 4 and Analysis Method 1, i.e. a spatial comparison between modeled FIM and model-based benchmark data. In Cahaba, this spatial analysis is called the Alpha Test.
## Selected Benchmark Data

### FEMA BLE
FEMA BLE studies use automated methods to develop HEC-RAS hydraulic models that produce flood inundation maps for specified flood magnitudes such as the 100- and 500-year recurrence interval flood. These BLE studies are typically performed on a Hydrologic Unit Code (HUC) 8 watershed scale. BLE models provide  a foundation for more detailed modeling efforts. For example, if a community wants more detailed flood maps, they can upgrade the BLE models to include ground survey data or bridges. BLE flood data is available on the Interagency Flood Risk Management’s (InFRM) Base Flood Elevation viewer (Figure 2). 

For this analysis, FIM evaluation involved comparison against FEMA depth grids (100-year and 500-year) and associated flows for BLE studies throughout Texas, Oklahoma, Arkansas, and New Mexico using the same discharge values with both approaches.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696781-40b65c84-8e5f-4950-b914-a4a6900efa4f.png width="650">
</p>

<p align="center">
    <em>Figure 1: FEMA BFE viewer contains BLE datasets such as depth grids and model data across the south-central U.S.<em>
</p>


### USGS and NWS Inundation Maps
Study results were collected from high quality flood studies performed on small river segments, typically between 1-10 miles in length, coinciding with select Advanced Hydrologic Prediction Service (AHPS) sites. These studies consisted of a static library of depth grids spanning a wide range of elevation. For example, a site may have inundation maps and grids spanning from an elevation of 100.0 ft to 120.0 ft with an inundation product at each 1 ft interval. Typically, these static libraries spanned across the flood categories (Action, Minor, Moderate, Major) for that site (Figure 3). These datasets were available from two sources, the USGS (for more information see https://fim.wim.usgs.gov/fim) and the NWS (for more information see https://water.weather.gov/ahps/inundation.php).

Generally, flows associated with supplied depth grids were not available, therefore, they were estimated from the rating curve associated with the site. In some instances, the USGS inundation studies did provide flows associated with supplied depth grids and these supplied flows were used in place of the rating curve. Flood maps, corresponding to Action, Minor, Moderate, and Major flood categories were programmatically selected for each site and assessed. It should be noted that not all AHPS sites had depth grids available for evaluation for every flood category. Additionally, some USGS inundation sites and NWS inundation sites were co-located. The USGS and NWS datasets were treated independently as there may have been differences in the associated flows as well as the benchmark grids themselves.   

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696826-45ebb53d-022a-422f-ae54-0ef2de62df24.png width="375">
</p>

<p align="center">
    <em>Figure 2: Example of Action, Flood, Moderate, and Major flood stages at an AHPS site<em>
</p>


## Analysis

An area-based comparison is employed using a contingency table approach.
<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132701517-88cc357a-d4d5-438d-a034-7c9114677f23.png width="500">
</p>
<p align="center">
    <em>Figure 3: Example contingency map.<em>
</p>

The predicted flood inundation map is evaluated against a benchmark dataset and divided into four categories (True Positive, False Positive, False Negative, and True Negative) and these categories comprise a 2x2 contingency table.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696858-4b24b1db-72f0-4633-ab15-733870246d88.png width="500">
</p>
<p align="center">
    <em>Figure 4: Example contingency table.<em>
</p>


Statistical metrics such as critical success index (CSI), false alarm ratio (FAR), and Probability of Detection (POD), also known as True Positive Rate (TPR), provide insight on how well a model performed relative to benchmark data. 
Sampson et al. (2015) notes that POD, which is sometimes referred to as “hit rate” in the literature, indicates how well the model replicates benchmark inundation without penalizing for overprediction. Wing et al. (2019) notes that POD can be thought of as the proportion of benchmark flooded areas that were predicted by the model and that it is a measure of the model’s tendency to underpredict. Sampson et al. (2015) and Wing et al. (2019) explain that FAR measures the model’s tendency to overpredict the benchmark inundation area and Wing et al. (2019) further explains that this metric can be thought of as the proportion of predicted flood areas which are dry in the benchmark. Of these three, CSI is the most discriminant metric where Sampson et al. (2015) explains that it is a combined score which extends on POD and FAR because it penalizes both overprediction and underprediction. Wing et al. (2019) explains that CSI can be thought of as representing model performance over floodplain areas only and that an average score of 0.66 indicates that about 2 in every 3 model pixels in the functional floodplain match the benchmark (Figure 6). 

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696871-e07df7b1-473a-461b-8b7c-ec18a881b24e.png width="750">
</p>
<p align="center">
    <em>Figure 5: Statistical metrics calculated using a 2x2 contingency table.<em>
</p>

To accomplish the area-based evaluations, benchmark datasets, depth grids from BLE and AHPS sites, were converted to binary rasters with areas of inundation encoded as a 1 and areas of no flooding encoded as a 0. The binary rasters were reprojected and resampled to align with FIM projection and resolution. Once a FIM map is created, using the input flows associated with the benchmark dataset, it is overlaid with the benchmark dataset and a contingency raster is created consisting of the four contingency table categories. A contingency table is populated by summing up the total area under each contingency category. An additional masked category is added to exclude areas such as lakes and levee protected areas (as supplied by the National Levee Database), where FIM is not well suited, from the calculations. The processing unit for FIM as well as BLE is the HUC 8 watershed and this serves as the domain extent for BLE contingency evaluations. The domain extent for AHPS studies is the maximum flood map within the static library for that site.

To perform comparisons on a rapid and regional basis, an automated evaluation software system was designed and used to perform the area-based comparisons. This area-based comparison produces inundation maps using the supplied or estimated flows associated with benchmark data, overlays the FIM-based inundation grids on the benchmark datasets, and produces a contingency raster consisting of all four contingency categories as well as masked areas (Figure 7). It then calculates a range of contingency metrics and records them to CSV and JSON files. 

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132701325-a1c85f97-9e90-4a5a-9c38-483413bc50d9.png width="850">
</p>
<p align="center">
    <em>Figure 7: Example contingency raster creation for a HUC8.<em>
</p>


# Sources

1. “FEMA Estimated Base Flood Elevation (estBFE) Viewer”, Federal Emergency Management Agency (FEMA), https://webapps.usgs.gov/infrm/estbfe/  (FEMA BLE datasets retrieved from this website)

2. “Flood Inundation Mapper”, United States Geological Survey (USGS), https://fim.wim.usgs.gov/fim/  (USGS FIM data retrieved via personal correspondence with Nicholas Estes)        

3. “NOAA Inundation Mapping Locations”, National Oceanic and Atmospheric Administration (NOAA),  https://water.weather.gov/ahps/inundation.php (NWS AHPS inundation maps retrieved from this website)

4. Sampson, C. C., Smith, A. M., Bates, P. D., Neal, J. C., Alfieri, L., & Freer, J. E. (2015). A high‐resolution global flood hazard model. Water resources research, 51(9), 7358-7381.

5. Wing, O. E., Sampson, C. C., Bates, P. D., Quinn, N., Smith, A. M., & Neal, J. C. (2019). A flood inundation forecast of Hurricane Harvey using a continental-scale 2D hydrodynamic model. Journal of Hydrology X, 4, 100039.

# Appendix: Benchmark Data Generation and Evaluation Process

## BLE Evaluation
BLE datasets contain spatial data including model cross sections attributed with flows for each cross section. These cross sections are intersected against the NWM river network (Figure A.1). The median flow for each segment is then calculated and used in flow file creation.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868211-17d1be48-c0ec-4307-8ecd-21e2ccedf8da.png width="400">
</p>
<p align="center">
    <em>Figure A.1: BLE Cross sections are intersected with NWM stream segments to get a flow value for each segment.<em>
</p>

BLE grids were transposed to the same resolution and coordinate system as FIM products. Inundated areas are coded as 1 and dry areas as 0 and are clipped to the HUC 8 boundary during the Alpha Test (Figure A.2).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868231-a5db86b8-c4f8-4d9c-8144-3f652758afc4.png width="500">
</p>
<p align="center">
    <em>Figure A.2: BLE data converted from depth to binary (wet = 1, dry = 0).<em>
</p>

The NWM feature IDs and flow values (in CMS) were then written to a flow file.  The Alpha Test then ingests the flow file and HAND data for the site and creates a contingency raster and calculates metrics (Figure A.3).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868243-1ea357fa-033d-450c-8053-4e6eef3c076a.png width="800">
</p>
<p align="center">
    <em>Figure A.3: BLE evaluation workflow.<em>
</p>

The Alpha Test requires a flow file and to find an appropriate HAND stage using the HAND synthetic rating curves. This stage value is selected on the HAND grid on a catchment basis and ultimately constitutes the FIM map (Figure A.4).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868257-88b18347-5405-4797-9623-8aeecc4f6531.png width="800">
</p>
<p align="center">
    <em>Figure A.4: Flow file to map creation using the HAND synthetic rating curve.<em>
</p>

## AHPS Evaluation
A typical AHPS dataset consisted of a static inundation library spanning a range of flood elevations. The static inundation library typically spanned across all four flood categories (Action, Minor, Moderate, Major). The Alpha Test evaluation considered four benchmark grids per AHPS site corresponding to the Action, Minor, Moderate, Major flood categories. The elevation (NAVD 88) for the benchmark grids was supplied. The benchmark grids were selected by converting the site categorical flood stages to elevations using the site datum. For example, if a site had an Action stage of 10 ft and a datum of 100 ft, the stage value is converted to an elevation by adding the datum (100 ft + 10 ft), this Action elevation (NAVD88) was then used to select an appropriate benchmark grid in the AHPS library. If the site datum was not in the proper vertical datum (e.g NGVD29) then it was converted to NAVD88 using the NOAA Tidal API (https://vdatum.noaa.gov/docs/services.html) prior to converting a flood category stage to elevation. A benchmark depth grid was selected for evaluation if its elevation was greater than or equal to the categorical flood elevation within 1 ft (Figure A.5). The Alpha Test evaluation extent was the maximum modeled depth grid for each site. This approach allows for automation, however, it is possible for false positives to be neglected for areas outside the analysis extent where the FIM method produces wet areas.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868276-67a00564-81cb-475f-8fb9-a57b00852dbe.png width="800">
</p>
<p align="center">
    <em>Figure A.5: Selecting inundation grids for evaluation from a static AHPS library.<em>
</p>

The selected benchmark grid was transformed to a binary raster so that values of 1 were wet and 0 were dry. The maximum inundation map for the static library served as the domain extent and the benchmark flood map and contingency metrics were only calculated within the domain extent (Figure A.6)

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868292-80e52e54-1993-4023-b41f-13054d8abc9c.png width="800">
</p>
<p align="center">
    <em>Figure A.6: Benchmark map creation for AHPS sites.<em>
</p>

Once the inundation maps were selected flows were calculated using the site rating curve. Typically, there were two sources for rating curves, the National River Location Database (NRLDB) and the USGS rating curve, and preference was given to the USGS rating curve. The rating curve is converted to an elevation (NAVD88) using the site datum.  A flow value is interpolated from the rating curve using the elevation of the selected flood map (Figure A.7). This flow value is then written to a flow file.  

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868308-4d36485a-6f2b-4966-9c24-e3815f29f690.png width="800">
</p>
<p align="center">
    <em>Figure A7: Flows associated with a static flood grid determined using the site rating curve. Benchmark grid elevations were determined from the gridname.<em>
</p>

In order to create FIM, a flow and a National Water Model (NWM) feature ID (attributed as feature_id) must be specified. NWM feature IDs associated with a AHPS site were determined using the OWP-WRDS API. The AHPS evaluations were assessed using the mainstems configuration and only NWM mainstems segments were selected. To ensure that only mainstems segments were selected a multi-pass system was developed:

1. Using the WRDS API, a collection of previously defined upstream gages were traced downstream all the way to the ocean outlet
2. All AHPS locations that were attributed “rfc_forecast_pt == True” were selected and traced downstream all the way to the ocean outlet.
3. All AHPS sites that contained inundation libraries were selected and traced downstream all the way to the ocean outlet.
4. All AHPS sites in Hawaii/Puerto Rico/ Virgin Islands were selected and traced downstream all the way to the ocean outlet.

The unique NWM segments from the above passes were collected into a mainstems database which constitutes all possible mainstems segments. When an individual AHPS site is assessed, it is traced upstream and downstream 10 miles in each direction using the WRDS API and then intersected against the mainstems database (Figure A8). The WRDS API selects all NWM feature IDs upstream of a site, including all tributary segments. By intersecting against the mainstems database these tributary segments are filtered out and FIM is only generated on mainstems.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868324-f992e805-a338-473a-9b0b-38467df51469.png width="800">
</p>
<p align="center">
    <em>Figure A8: Selection of mainstem segments associated with AHPS locations.<em>
</p>

Once the appropriate NWM feature IDs are determined, the information is written to a flow file consisting of the NWM feature ID and the flow (in CMS).  The Alpha Test then ingests the flow file and HAND data for the site and creates a contingency raster and calculates metrics (Figure A.9).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132868335-2aa7e44c-6d50-438b-ac4c-3f110325e6e7.png width="800">
</p>
<p align="center">
    <em>Figure A.9: Evaluation workflow for AHPS locations.<em>
</p>

There were a number of AHPS sites that had inundation studies performed (both USGS and NWS), however, they were not evaluated for reasons including:

1. Missing flow data (no rating curve) or no maps within the selection window
2. Missing HAND or crosswalk errors
3. Some USGS studies spanned multiple AHPS sites with multiple flows specified at a site
4. Entirely within a waterbody (no FIM mapping)

For the plots in this paper comparing FIM1, FIM2, and FIM3, evaluations occurred at 82 of the 133 USGS sites and 154 of the 189 NWS sites with inundation maps.  As evaluations continue, additional sites will be added where possible.


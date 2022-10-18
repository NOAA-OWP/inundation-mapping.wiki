FIM4

# About Inundation Mapping
Inundation Mapping is a growing software repository designed to generate Height Above Nearest Drainage (HAND) grids and synthetic rating curves (SRCs) for use in flood inundation mapping (FIM). Inundation Mapping techniques use and build upon established hydrologic conditioning principles. The Inundation Mapping development project began in early 2020, emphasizing a shift in the HAND dataset production software to use open-source tools and associated software. Inundation Mapping is maintained by a small team of hydrologists, geographers, and software engineers at the NOAA National Water Center, but all are welcome to collaborate.


Inundation Mapping code is consistently being changed and upgraded. The current version is FIM4. It overcomes the catchment boundary issues and introduces generalized main stem (GMS) and Branch Zero to overcome processing speed.The repository is currently undergoing a significant documentation phase and a dependency refactor. Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/cahaba/blob/dev/docs/CHANGELOG.md) for the latest updates. For stability, we advise using the [latest released version of Inundation Mapping](https://github.com/NOAA-OWP/cahaba/releases). Check out the Inundation Mapping [Quick Facts](https://github.com/NOAA-OWP/cahaba/wiki/Inundation-Mapping-Quick-Facts) or the [Known Issues and Opportunities for Improvement](https://github.com/NOAA-OWP/cahaba/wiki/Known-Shortcomings-and-Opportunities-for-Improvement) pages. Check out the [README](https://github.com/NOAA-OWP/cahaba/blob/dev/README.md) for information on getting started or to see scientific credits and references.


The Inundation Mapping repository includes functionality to evaluate the performance of HAND-derived FIMs using benchmark data derived from comparisons against FEMA BLE, USGS, RAS2FIM, IFC, and NWS models. This page describes the basic evaluation methodology used in the Inundation Mapping evaluation software.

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


# Inundation Mapping Implementation (Alpha Test)
While a full-scale evaluation effort using all of the aforementioned benchmark datasets and analysis methods is possible, the Inundation Mapping  repository currently supports Benchmark Data option 4 and Analysis Method 1, i.e. a spatial comparison between modeled FIM and model-based benchmark data. **In Inundation Mapping, this spatial analysis is called the Alpha Test.**
## Selected Benchmark Data

### FEMA BLE
FEMA BLE studies use automated methods to develop HEC-RAS hydraulic models that produce flood inundation maps for specified flood magnitudes such as the 100- and 500-year recurrence interval flood. These BLE studies are typically performed on a Hydrologic Unit Code (HUC) 8 watershed scale. BLE models provide  a foundation for more detailed modeling efforts. For example, if a community wants more detailed flood maps, they can upgrade the BLE models to include ground survey data or bridges. BLE flood data is available on the Interagency Flood Risk Management’s (InFRM) Base Flood Elevation viewer (Figure 1). 

For this analysis, FIM evaluation involved comparison against FEMA depth grids (100-year and 500-year) and associated flows for BLE studies throughout Texas, Oklahoma, Arkansas, and New Mexico using the same discharge values with both approaches.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696781-40b65c84-8e5f-4950-b914-a4a6900efa4f.png width="650">
</p>

<p align="center">
    <em>Figure 1: FEMA BFE viewer contains BLE datasets such as depth grids and model data across the south-central U.S.<em>
</p>


### USGS and NWS Inundation Maps
Study results were collected from high quality flood studies performed on small river segments, typically between 1-10 miles in length, coinciding with select Advanced Hydrologic Prediction Service (AHPS) sites. These studies consisted of a static library of depth grids spanning a wide range of elevation. For example, a site may have inundation maps and grids spanning from an elevation of 100.0 ft to 120.0 ft with an inundation product at each 1 ft interval. Typically, these static libraries spanned across the flood categories (Action, Minor, Moderate, Major) for that site (Figure 2). These datasets were available from two sources, the USGS (for more information see https://fim.wim.usgs.gov/fim) and the NWS (for more information see https://water.weather.gov/ahps/inundation.php).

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
Sampson et al. (2015) notes that POD, which is sometimes referred to as “hit rate” in the literature, indicates how well the model replicates benchmark inundation without penalizing for overprediction. Wing et al. (2019) notes that POD can be thought of as the proportion of benchmark flooded areas that were predicted by the model and that it is a measure of the model’s tendency to underpredict. Sampson et al. (2015) and Wing et al. (2019) explain that FAR measures the model’s tendency to overpredict the benchmark inundation area and Wing et al. (2019) further explains that this metric can be thought of as the proportion of predicted flood areas which are dry in the benchmark. Of these three, CSI is the most discriminant metric where Sampson et al. (2015) explains that it is a combined score which extends on POD and FAR because it penalizes both overprediction and underprediction. Wing et al. (2019) explains that CSI can be thought of as representing model performance over floodplain areas only and that an average score of 0.66 indicates that about 2 in every 3 model pixels in the functional floodplain match the benchmark (Figure 5). 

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
    <img src=https://user-images.githubusercontent.com/69594899/132871963-4f252c6c-5d3c-4ebf-829c-88242a2aa12a.png width="500">
</p>
<p align="center">
    <em>Figure A.2: BLE data converted from depth to binary (wet = 1, dry = 0).<em>
</p>

The NWM feature IDs and flow values (in CMS) were then written to a flow file.  The Alpha Test then ingests the flow file and HAND data for the site and creates a contingency raster and calculates metrics (Figure A.3).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132877372-bc678d7d-ffff-47ab-96de-6a0fd5721fcf.png width="800">
</p>
<p align="center">
    <em>Figure A.3: BLE evaluation workflow.<em>
</p>

The Alpha Test requires a flow file and to find an appropriate HAND stage using the HAND synthetic rating curves. This stage value is selected on the HAND grid on a catchment basis and ultimately constitutes the FIM map (Figure A.4).

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132877675-234edbbb-f63a-4179-871c-f40e373a9e9b.png width="800">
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
    <img src=https://user-images.githubusercontent.com/69594899/132878311-2388fe39-0298-4e52-9f39-ea2bc08d4229.png width="800">
</p>
<p align="center">
    <em>Figure A.6: Benchmark map creation for AHPS sites.<em>
</p>

Once the inundation maps were selected flows were calculated using the site rating curve. Typically, there were two sources for rating curves, the National River Location Database (NRLDB) and the USGS rating curve, and preference was given to the USGS rating curve. The rating curve is converted to an elevation (NAVD88) using the site datum.  A flow value is interpolated from the rating curve using the elevation of the selected flood map (Figure A.7). This flow value is then written to a flow file.  

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132878560-4e748b73-6e58-436d-8902-e5b92984676f.png width="650">
</p>
<p align="center">
    <em>Figure A7: Flows associated with a static flood grid determined using the site rating curve. Benchmark grid elevations were determined from the gridname.<em>
</p>

In order to create FIM, a flow and a National Water Model (NWM) feature ID (attributed as feature_id) must be specified. NWM feature IDs associated with a AHPS site were determined using the OWP-WRDS API. The AHPS evaluations were assessed using the mainstems configuration and only NWM mainstems segments were selected. To ensure that only mainstems segments were selected a multi-pass system was developed:

1. Using the WRDS API, a collection of previously defined upstream gages were traced downstream all the way to the ocean outlet
2. All AHPS locations that were attributed `rfc_forecast_pt == True` were selected and traced downstream all the way to the ocean outlet.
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
    <img src=https://user-images.githubusercontent.com/69594899/132878890-862679cc-0ad1-4cbb-898a-e39179046f24.png width="800">
</p>
<p align="center">
    <em>Figure A.9: Evaluation workflow for AHPS locations.<em>
</p>

There were a number of AHPS sites that had inundation studies performed (both USGS and NWS), however, they were not evaluated for reasons including:

1. Missing flow data (no rating curve) or no maps within the selection window
2. Missing HAND or crosswalk errors
3. Some USGS studies spanned multiple AHPS sites with multiple flows specified at a site
4. Entirely within a waterbody (no FIM mapping)


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c1f943a0-7fff-ce70-49ce-c67dbb16a4db"><div dir="ltr" style="margin-left:-54pt;" align="left">

As reported | Full Name | Plain English | Formula | Also Known As
-- | -- | -- | -- | --
true_negatives_count | true_negatives_count | # cells classified as true negative | ∑ TN | Correct Negatives
false_negatives_count | false_negatives_count | # cells classified as false negative | ∑ FN | Misses
true_positives_count | true_positives_count | # cells classified as true positive | ∑ TP | Hits
false_positives_count | false_positives_count | # cells classified as false positive | ∑ FP | False Alarm
contingency_tot_count | contingency_tot_count | total number of cells classified | TP + FP + TN + FN |  
cell_area_m2 | cell_area_m2 | Area of cell (m2) | Xres * Yres |  
TP_area_km2 | True Positive Area (km2) | Total area that is True Positive (in km2) | TP * area of cell |  
FP_area_km2 | False Positive Area (km2) | Total area that is False Positive (in km2) | FP * area of cell |  
TN_area_km2 | True Negative Area (km2) | Total area that is True Negative (in km2) | TN * area of cell |  
FN_area_km2 | False Negative Area (km2) | Total area that is False Negative (in km2) | FN * area of cell |  
contingency_tot_area_km2 | Contingency Table Total Area (km2) | Total area classified by contingency table (in km2) | TParea + FParea + TNarea + FNarea |  
predPositive_area_km2 | Predicted Positive Area (km2) | Area that is modeled as wet | TP + FP |  
predNegative_area_km2 | Predicted Negative Area (km2) | Area that is modeled as dry | TN + FN |  
obsPositive_area_km2 | Observed Positive Area (km2) | Observed area that is wet | TP + FN |  
obsNegative_area_km2 | Observed Negative Area (km2) | Observed area that is dry | TN + FP |  
positiveDiff_area_km2 | Positive Difference Area (km2) | Difference Predicted Positive area and Observed Positive area | predPositive - obsPositive |  
CSI | Critical Success Index | How well do predicted wet areas correspond to observed wet areas? | TP / (TP + FP + FN) |  
FAR | False Alarm Ratio | What fraction of predicted wet areas actually did not occur | FP / (TP + FP) = FP / predPositive | Not to be confused with False alarm rate
TPR | True Positive Rate | What fraction of observed wet areas were correctly predicted | TP / (TP + FN) =TP / obsPositive | Probability of Detection (POD), Hit Rate, Correct %, Recall
TNR | True Negative Rate | What fraction of observed dry areas were correctly predicted | TN / (TN + FP) = TN / obsNegative |  
PPV | Positive Predictive Values | What fraction of predicted wet areas actually occurred | TP / (TP + FP) = TP / predPositive | Precision
NPV | Negative Predictive Values | What fraction of predicted dry areas actually occurred | TN / (TN + FN) = TN / predNegative |  
ACC | Accuracy | What fraction of the total area was correctly predicted | (TP + TN) / (TP+FP+TN+FN) = (TP + TN) / (Total) |  
Bal_ACC | Balanced Accuracy | Average of TPR and TNR | mean (TPR, TNR) |  
MCC | Matthews Correlation Coefficient | Correlation coefficient between predicted dataset and observed dataset. Higher correlation between predicted and observed = higher MCC scores | (TP*TN - FP*FN)/square_root((TP+FP)*(TP+FN)*(TN+FP)*(TN+FN)) | Phi Coefficient
EQUITABLE_THREAT_SCORE | Equitable Threat Score | How well did the predicted wet areas correspond to the observed wet areas (accounting for hits due to chance) | (TP - a_ref) / (TP - a_ref + FP + FN)where: a_ref = ((TP + FP)*(TP + FN)) / (TN+FN+TP+FP) | GilbertSkill Score
PREVALENCE | Prevalence | What fraction of the total area was observed to be wet | (TP + FN) / (TP + FP + TN + FN) = obsPositive / Total |  
BIAS | Bias | Ratio of predicted wet area to observed wet area. Neglects accuracy. | (TP + FP) / (TP + FN) = predPositive / obsPositive | Area Ratio, Frequency Bias
F1_SCORE | F1 Score | Harmonic mean of TPR and PPV (TPR and PPV have to be high to have high F1) | (2*TP) / (2*TP + FP + FN) |  
TP_perc | True Positive Percent |   |   |  
FP_perc | False Positive Percent |   |   |  
TN_perc | True Negative Percent |   |   |  
FN_perc | False Negative Percent |   |   |  
predPositive_perc | Predicted Positive Percent |   |   |  
predNegative_perc | Predicted Negative Percent |   |   |  
obsPositive_perc | Observed Positive Percent |   |   |  
obsNegative_perc | Observed Negative Percent |   |   |  
positiveDiff_perc | Positive Difference Percent |   |   |  
masked_count | Masked Count | # cells excluded from domain due to masking (e.g. Lakes) | ∑ masked | CONTINGENCY TABLE DEVELOPED AFTER MASKED AREAS REMOVED
masked_perc | Masked Percent | Percent of total domain that is masked (e.g. Lakes) | 100*(Masked / (TP+FN+FP+TN+Masked))
masked_area_km2 | Masked Area (km2) | area of masked cells (e.g. Lakes) | Masked * area of cell

</div><br /></b><!--EndFragment-->
</body>
</html>

### Background
A hydrofabric is an underlying set of data that is used to create a digital representation of a hydrologic model. The Inundation Mapping hydrofabric represents the fundamental components of the flood inundation mapping (FIM) model. The Inundation Mapping hydrofabric is derived from the National Hydrography Dataset - High Resolution ([NHDPlusHR](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)). Inundation Mapping hydrofabric layers include NHDPlusHR-derived streams, NHDPlusHR elevation rasters, the Watershed Boundary Dataset (WBD), NWM v2.1 flowlines, NWM v2.1 catchments, NWM v2.1 lakes, the National Levee Database, USGS gages, RFC forecasting sites (AHPS/NWS), [OpenStreetMap](https://osmdata.openstreetmap.de/data/water-polygons.html) coastal boundaries, and [GLAHF](https://www.glahf.org/data) Great Lakes boundaries.

For more information on these layers, please see the Inundation Mapping [Input Data Dictionary](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Input-Data-Dictionary).

### Crosswalking Between Different Hydrofabrics
The Inundation Mapping FIM model produces synthetic rating curves for each catchment/stream segment but does not generate streamflow data. Catchments in the current implementation of Inundation Mapping must be crosswalked to the National Water Model (NWM) hydrofabric in order to generate predictions (this process occurs towards the end of the HAND production process). Crosswalking is the process by which catchments from one hydrofabric (e.g. Inundation Mapping) are spatially and tabularly related to catchments from another hydrofabric (e.g. NWM).

Currently, the NWM hydrofabric is derived from the National Hydrography Dataset - Medium Resolution, which has a lower stream density than the NHDPlusHR stream network. Because Inundation Mapping uses the NHDPlusHR dataset, the it is necessary for Inundation Mapping to subset the NHDPlusHR to align with the stream network density of the NWM while maintaining the higher resolution geometry required for FIM. More information about the NWM hydrofabric can be found [here](https://ral.ucar.edu/sites/default/files/public/projects/wrf_hydro/technical-description-user-guide/wrf-hydro-v5.1.1-technical-description.pdf). 

### Preprocessing

The following Python scripts can be used to download and preprocess the Inundation Mapping input data to prepare it for HAND production. If you are interested in downloading the final outputs, please see instructions on the [Read Me](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/README.md).

1. `acquire_and_preprocess_inputs.py` - downloads NHDPlusHR rasters/vectors as well as the WBD dataset. 

2. `aggregate_vector_inputs.py` - adds NHD value added attributes (VAA), subsets HR stream density for full resolution and mainstem FIM networks, and aggregates streams and headwater point layers for the NWM v2.1 domain.

3. `preprocess_rasters.py` - Reprojects elevation rasters to `USA_Contiguous_Albers_Equal_Area_Conic_USGS_version`, converts elevation from centimeters to meters, sets grid blocksize and nodata value.

Please note that a sample of these inputs is available on an Amazon S3 Bucket, made available through ESIP. Please refer to the [Read Me](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/README.md) for instructions on how to access.


### Aggregating Vectors

Vector preprocessing is an important step, and the details are subject to change as input data is updated or new versions of Inundation Mapping are released. NWM full resolution (FR) headwater points are derived from the headwaters of the NWM v2.1 flowlines layer. RFC forecasting points are used to define mainstem (MS) headwater points. Tracing downstream from these MS headwater points, MS NWM v2.1 stream and catchment segments are identified and labeled using the `mainstem` attribute in the original layers. In addition to headwater points, stream intersection points are defined for HUC4 and HUC8 boundaries. This is to ensure that incoming streams with headwaters beyond the extent of processing are accounted for in the model. 

The following steps are processed at the HUC4 scale and then aggregated into layers covering the entire NWM v2.1 domain.
* NHD value added attributes are joined to the NHDPlusHR stream layers to provide network traversal information and to filter out coastline and underground conduit features.
* FR headwater points are used to identify NHDPlusHR headwater segments by proximity. These NHDPlusHR headwater segments are traced downstream and subset to provide a FR stream layer with NHDPlusHR geometry and attributes. A similar approach is used to define MS NHDPlusHR segments using RFC forecasting points as headwaters, but like the NWM layers, MS segments are identified in the attributes of the FR layer. 
* FR headwater points, MS headwater points, and HUC intersection points are all aggregated in to a single layer. Headwater point geometries are adjusted to ensure they are on the NHDPlusHR segments.
* In the current release, NHDPlusHR headwater segments are split at the adjusted headwater point using linear referencing. This decision was made because the NHDPlusHR stream segments vary widely in length and this approach prevents mapping further upstream than the NWM v2.1 headwaters. This is why the input vector layers have `adj` in the name. MS headwater segment geometry is not altered since it is a subset of the FR network. 

`agg_nhd_headwaters_adj.gpkg` and `agg_nhd_streams_adj.gpkg` are the aggregated products of the workflow described above and are used as the stream and headwater inputs to the Inundation Mapping HAND workflow.

### Background
A hydrofabric is an underlying set of data that is used to create a digital representation of a hydrologic model. The Inundation Mapping hydrofabric represents the fundamental components of the flood inundation mapping (FIM) model. The Inundation Mapping hydrofabric is derived from the National Hydrography Dataset - High Resolution ([NHDPlusHR](https://www.usgs.gov/core-science-systems/ngp/national-hydrography/nhdplus-high-resolution)). Inundation Mapping hydrofabric layers include NHDPlusHR-derived streams, NHDPlusHR elevation rasters, the Watershed Boundary Dataset (WBD), NWM v2.1 flowlines, NWM v2.1 catchments, NWM v2.1 lakes, the National Levee Database, USGS gages, RFC forecasting sites (AHPS/NWS), [OpenStreetMap](https://osmdata.openstreetmap.de/data/water-polygons.html) coastal boundaries, and [GLAHF](https://www.glahf.org/data) Great Lakes boundaries.

For more information on these layers, please see the Inundation Mapping [Input Data Dictionary](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Input-Data-Dictionary).

### Crosswalking Between Different Hydrofabrics
The Inundation Mapping FIM model produces synthetic rating curves for each catchment/stream segment but does not generate streamflow data. Catchments in the current implementation of Inundation Mapping must be crosswalked to the National Water Model (NWM) hydrofabric in order to generate predictions (this process occurs towards the end of the HAND production process). Crosswalking is the process by which catchments from one hydrofabric (e.g. Inundation Mapping) are spatially and tabularly related to catchments from another hydrofabric (e.g. NWM).

Currently, the NWM hydrofabric is derived from the National Hydrography Dataset - Medium Resolution, which has a lower stream density than the NHDPlusHR stream network. Because Inundation Mapping uses the NHDPlusHR dataset, the it is necessary for Inundation Mapping to subset the NHDPlusHR to align with the stream network density of the NWM while maintaining the higher resolution geometry required for FIM. More information about the NWM hydrofabric can be found [here](https://ral.ucar.edu/sites/default/files/public/projects/wrf_hydro/technical-description-user-guide/wrf-hydro-v5.1.1-technical-description.pdf). 

### Preprocessing

The following Python scripts can be used to download and preprocess the Inundation Mapping input data to prepare it for HAND production. If you are interested in downloading the final outputs, please see instructions on the [Read Me](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/README.md).

1. `acquire_and_preprocess_inputs.py` - downloads NHDPlusHR rasters/vectors as well as the WBD dataset. 

2. `aggregate_vector_inputs.py` - adds NHD value added attributes (VAA), subsets HR stream density for full resolution and mainstem FIM networks, and aggregates streams and headwater point layers for the NWM v2.1 domain.

3. `preprocess_rasters.py` - Reprojects elevation rasters to `USA_Contiguous_Albers_Equal_Area_Conic_USGS_version`, converts elevation from centimeters to meters, sets grid blocksize and nodata value.

Please note that a sample of these inputs is available on an Amazon S3 Bucket, made available through ESIP. Please refer to the [Read Me](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/README.md) for instructions on how to access.


### Aggregating Vectors

Vector preprocessing is an important step, and the details are subject to change as input data is updated or new versions of Inundation Mapping are released. NWM full resolution (FR) headwater points are derived from the headwaters of the NWM v2.1 flowlines layer. RFC forecasting points are used to define mainstem (MS) headwater points. Tracing downstream from these MS headwater points, MS NWM v2.1 stream and catchment segments are identified and labeled using the `mainstem` attribute in the original layers. In addition to headwater points, stream intersection points are defined for HUC4 and HUC8 boundaries. This is to ensure that incoming streams with headwaters beyond the extent of processing are accounted for in the model. 

The following steps are processed at the HUC4 scale and then aggregated into layers covering the entire NWM v2.1 domain.
* NHD value added attributes are joined to the NHDPlusHR stream layers to provide network traversal information and to filter out coastline and underground conduit features.
* FR headwater points are used to identify NHDPlusHR headwater segments by proximity. These NHDPlusHR headwater segments are traced downstream and subset to provide a FR stream layer with NHDPlusHR geometry and attributes. A similar approach is used to define MS NHDPlusHR segments using RFC forecasting points as headwaters, but like the NWM layers, MS segments are identified in the attributes of the FR layer. 
* FR headwater points, MS headwater points, and HUC intersection points are all aggregated in to a single layer. Headwater point geometries are adjusted to ensure they are on the NHDPlusHR segments.
* In the current release, NHDPlusHR headwater segments are split at the adjusted headwater point using linear referencing. This decision was made because the NHDPlusHR stream segments vary widely in length and this approach prevents mapping further upstream than the NWM v2.1 headwaters. This is why the input vector layers have `adj` in the name. MS headwater segment geometry is not altered since it is a subset of the FR network. 

`agg_nhd_headwaters_adj.gpkg` and `agg_nhd_streams_adj.gpkg` are the aggregated products of the workflow described above and are used as the stream and headwater inputs to the Inundation Mapping HAND workflow.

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

### Processing Resolution
Inundation Mapping is currently configured to perform processing at a spatial resolution of 10m. The long-term plan includes a higher-resolution (LiDAR) configuration.

### Processing Units
Inundation Mapping performs its processing at the HUC8 scale. All posted Inundation Mapping outputs and model evaluation metrics are generated at the HUC8 scale. HAND and SRC outputs are in meters.

### Extent Configurations
Inundation Mapping supports "full-resolution" (FR) and "mainstem" (MS) configurations. The FR configuration mostly aligns with the National Water Model stream network. The MS configuration mostly aligns with the National Water Model stream segments downstream of official Advanced Hydrologic Prediction Service (AHPS) sites.

The development of multiple configurations is a workaround for a well-documented issue observed in a FR-only HAND grid, where generated FIMs tend to underpredict inundation in main-stem rivers. This specific type of underprediction results from FIM restriction at HAND catchment boundaries.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132707878-fd9145d2-b837-4c7b-89ea-4f9191c42bff.png width="600">
</p>

<p align="center">
    <em> Example of MS (left) and FR (right) configurations for HUC 12090301.<em>
</p>

### Source Data
Inundation Mapping data sources include the NHDPlus HR, the National Water Model (NWM), the Advanced Hydrologic Prediction Service (AHPS), the National Levee Database (NLD), the USGS Watershed Boundary Dataset (WBD), and other ancillary datasets.

See [Input Data Dictionary](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Input-Data-Dictionary) for more information.

### Accuracy
Generally, the Inundation Mapping HAND is a "high-flow" model, meaning it performs better at higher flows than at lower flows. Two primary reasons for this behavior are 1) the lack of represented bathymetry in the 10m DEM (HAND underestimates in-channel conveyance area) and 2) the Manning’s roughness values in the Inundation Mapping HAND model have been predominantly optimized for model skill at high magnitude flood conditions (i.e. 100yr+ flows).

The Inundation Mapping team has developed automated evaluation software to measure FIM performance in multiple flow scenarios. This software is used to ensure that enhancements and bug fixes improve skill broadly across our national testing domain, and to protect against regressions.

See [Evaluating HAND Performance](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Evaluating-HAND-Performance) for more information.

### Estimating Bathymetry
The 3DEP 10-meter terrain does not account for bathymetry because, in most instances, the elevation along streams reflects a water surface elevation at the time the DEM was captured, not the channel bottom. This means that the drainage elevation or 0 values in the HAND grid do not represent the elevation of the channel bottom. To compensate for the limited availability of observed bathymetry elevation data across the country, Cahaba uses a [Bathymetry Adjusted Rating Curve (BARC)](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Synthetic-Rating-Curve-Enhancements#estimating-bathymetry) routine to estimate the unaccounted for channel volume for each stream segment (mainstem configuration only). 

See [Synthetic Rating Curves Enhancements](https://github.com/NOAA-OWP/inundation-mappingcahaba/wiki/Synthetic-Rating-Curve-Enhancements) for more information.

### Versioning
The Inundation Mapping project adheres to [Semantic Versioning](https://semver.org/). Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/docs/CHANGELOG.md) for details on the latest changes. If downloading this software, we recommend getting the [latest official release](https://github.com/NOAA-OWP/inundation-mappingcahaba/releases). 

### Getting Involved
Please refer to the Inundation Mapping [README](https://github.com/NOAA-OWP/inundation-mappingcahaba/blob/dev/README.md) for details on getting involved.

This page lists some, but not all, of the known issues and opportunities for HAND improvement.

## Known Shortcomings

#### Inability of HAND-Derived FIMs to Overtop Catchment Boundaries
This issue is being addressed by another NWC project (Disaster Supplemental), which seeks to use a Generalized Mainstem Solution (GMS). GMS is similar to the multi-extent configuration used in Inundation Mapping, but with added complexity. This project is a fork of the Inundation Mapping repository and is named [fim_4](https://github.com/NOAA-OWP/fim_4). The GMS solution is expected to be integrated into Inundation Mapping in early 2022.

#### Lack of Channel Bathymetry Data
The 10m currently used by Inundation Mapping does not include a detailed representation of channel bathymetry. When the 10m DEMs were collected, the sensors  could not penetrate the surface water and image the channel bottom. As a result, the water surface elevation at the time of the DEM's collection constitute the elevation values within rivers. This lack of channel bathymetry information often results in an overprediction of flooding by HAND-derived inundation maps, and is most pronounced at lower flows.

#### Synthetic Rating Curves (SRCs)
SRCs are used to interpolate a stage from a discharge value. There are several known shortcomings associated with the 10m HAND-derived SRCs, including a tendency to overpredict stage at low flows (see Lack of Channel Bathymetry Data). To combat this issue, there is an ongoing effort within Inundation Mapping to estimate and represent bathymetry in the SRCs.

#### Lack of Confidence in Channel/Floodplain Roughness (Manning's n)
Manning's Equation is used to convert modeled streamflow values into stage values, which are then applied to the HAND grid to yield a flood inundation map. This equation is very sensitive to Manning's n, used most commonly as a value approximation of channel and floodplain roughness. Because roughness is dynamic across space and time, with features appearing and disappearing with increasing distance from the channel, and with seasonal changes in vegetation, it is very difficult to settle on a Manning's n value that yields consistently good performance.

Some of the ongoing efforts to optimize Manning's n include, but are not limited to:
* A multi n approach, where different N values are used in different parts of the channel
* Using n values established by studies of landcover
* Calibration using priori knowledge, observed FIM boundaries, or higher-fidelity models

#### Thalweg "Notch" Resulting from Longitudinal Elevation Drops
In hydroconditioning, DEMs are treated so that thalwegs elevations are forced to decrease in the downstream direction. Occasionally, a large thalweg drop is encountered and the following thalweg pixel elevations may be unrealistically lower than its adjacent pixel elevations. There are some checks to protect against some of this behavior, but it is still a [lingering issue](https://github.com/NOAA-OWP/cahaba/issues/303).

## Opportunities for Improvement

#### LiDAR Testing
Future Inundation Mapping work seeks to experiment with HAND production using LiDAR, where available.
#### Code Optimization
In general, the Inundation Mapping codebase is modular and relatively computationally efficient. But there is always room for improvement. Furthermore, with an eye towards future LiDAR development, we expect that some of the existing Inundation Mapping code will need to be refactored to handle the larger LiDAR datasets.

This page contains descriptions of the primary output data from the NWC Inundation Mapping codebase. This page will be updated over time as the codebase evolves.

### hydroTable.csv
This file contains HAND-derived variables describing the channel/overbank geometry and corresponding synthetic rating curve attributes for each flowline.

_**Standard Outputs in each hydroTable.csv**_
| Variable 	| Description 	| Units |
| ------------- 	| ------------- 	| ------------- |
| AREASQKM	| Catchment area (HydroID catchment)	| square kilometers |
| BedArea (m2)	| Inundated ground-surface area	| square meters |
| discharge_cms	| Calculated discharge from Manning's equation (modified if `barc_on` or `vmann_on` or `adjust_src_on` = True)	| cubic meters per second |
| feature_id	| Common identifier value for each NWM Flowline	|  |
| HUC	| Unique watershed hydrologic unit code (HUC8)	|  |
| HydraulicRadius (m)	| Inundated hydraulic radius (reach-averaged) (modified if `barc_on = True`)	| meters |
| HydroID	| NWC FIM unique identifier for stream segments/catchments	|  |
| LakeID	| Unique identifier for lake water bodies (values = -999 represent a non-lake segment)	|  |
| LENGTHKM	| Length of HydroID flowline (pixel-to-pixel calculated distance)	| kilometers |
| ManningN	| Manning's roughness (includes any adjustments applied - see `barc_on`, `vmann_on`,  & `adjust_src_on`)	| unitless |
| NextDownID	| Common identifier of the next downstream flowline (HydroID)	|  |
| Number of Cells	| Number of HAND cells inundated at a given stage	|  |
| order_	| Strahler stream order value (obtained from USGS NHD Flowline attributes)	|  |
| SLOPE	| Channel thalweg longitudinal slope	| unitless |
| stage	| River height above the HAND-derived catchment outlet	| meters |
| submitter	| Text identifier for tracking the source of the most  recent observation data provided to the localized calibration/optimization routine	|  |
| SurfaceArea (m2)	| Water surface area of inundated cells	| square meters |
| TopWidth (m)	| Reach averaged width of the water surface (inundated area / stream length)	| meters |
| Volume (m3)	| Water-occupied volume (modified if `barc_on  = True`)	| cubic meters |
| WetArea (m2)	| Water-occupied cross-section area (reach-averaged) (modified if `barc_on = True`)	| square meters |
| WettedPerimeter (m)	| Water-occupied wetted perimeter (reach-averaged)	| meters |


_**Additional Output Variables appended during [Synthetic Rating Curve Post-processing](https://github.com/NOAA-OWP/inundation-mapping/wiki/Synthetic-Rating-Curve-Enhancements)**_
| Variable | Description | Units |
| ------------- | ------------- | ------------- |
| adjust_ManningN	| Manning's roughness value calculated during localized calibration/optimization routine (computed from observations)	|  |
| adjust_src_on	| Boolean identifying if localized calibration/optimization adjustments are applied to the ManningN variable	|  |
| barc_on	| Boolean identifying if bathymetry adjustment is applied to the discharge calculation (True=applied; False=not-applied)	|  |
| chann_volume_ratio	| Channel (vs. overbank) ratio of the total inundated volume	| unitless |
| default_discharge_cms	| Previous value of discharge_cms (differs from discharge_cms when `adjust_src_on=True`)	|  |
| default_ManningN	| Previous value of ManningN (differs from `ManningN` when `adjust_src_on=True`)	|  |
| last_updated	| Date/time stamp identifying the most recent observation data provided to the localized calibration/optimization routine	|  |
| orig_discharge_cms	| Original calculated discharge from Manning's equation (prior to rating curve modifications)	| cubic meters per second |
| orig_HydraulicRadius (m)	| Original inundated hydraulic radius (reach-averaged) (prior to rating curve modifications)	| meters |
| orig_ManningN	| Default Manning's roughness (FIM3 applies initial value of 0.06 globally)	| unitless |
| orig_Volume (m3)	| Original water-occupied volume (prior to rating curve modifications)	| cubic meters |
| orig_WetArea (m2)	| Original water-occupied cross-section area (reach-averaged) (prior to rating curve modifications)	| square meters |
| vmann_on	| Boolean identifying if variable/composite roughness is applied (True=applied; False=not applied)	|  |

***

### demDerived_reaches_split_filtered_addedAttributes_crosswalked.gpkg
Multiline layer containing DEM-derived stream segments with crosswalked NWM feature_id attribute. Attributes: 
| Variable 	| Description 	| Units |
| ------------- 	| ------------- 	| ------------- |
| areasqkm	| Catchment area (HydroID catchment)	| square kilometers |
| feature_id	| Common identifier value for the corresponding NWM Flowline	|  |
| fid	| Unique ID key	|  |
| From_Node	| Upstream node ID	|  |
| HydroID	| NWC FIM unique identifier for stream segments/catchments	|  |
| LakeID	| Unique identifier for lake water bodies (values = -999 represent a non-lake segment)	|  |
| LengthKm	| Length of HydroID flowline (pixel-to-pixel calculated distance)	| kilometers |
| ManningN	| Default ManningN value (channel)	|  |
| max_thal_elev	| Maximum thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| med_thal_elev	| Median thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| min_thal_elev	| Minimum thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| NextDownID	| Common identifier of the next downstream NWM Flowline (feature_id)	|  |
| order_	| Strahler stream order value (obtained from USGS NHD Flowline attributes)	|  |
| S0	| Channel thalweg longitudinal slope	| unitless |
| src_calibrated	| Boolean attribute identifying whether any localized calibration has been applied to the synthetic rating curve	|  |
| To_Node	| Downstream node ID	|  |

***

### gw_catchments_reaches_filtered_addedAttributes_crosswalked.gpkg
Multipolygon layer containing a catchment polygon for each HydroID stream segment with crosswalked NWM feature_id attribute. Attributes: 
| Variable 	| Description 	| Units |
| ------------- 	| ------------- 	| ------------- |
| areasqkm	| Catchment area (HydroID catchment)	| square kilometers |
| feature_id	| Common identifier value for the corresponding NWM Flowline	|  |
| fid	| Unique ID key	|  |
| From_Node	| Upstream node ID	|  |
| HydroID	| NWC FIM unique identifier for stream segments/catchments	|  |
| LakeID	| Unique identifier for lake water bodies (values = -999 represent a non-lake segment)	|  |
| LengthKm	| Length of HydroID flowline (pixel-to-pixel calculated distance)	| kilometers |
| max_thal_elev	| Maximum thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| med_thal_elev	| Median thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| min_thal_elev	| Minimum thalweg elevation value within the HydroID catchment	| meters (NAVD88) |
| NextDownID	| Common identifier of the next downstream NWM Flowline (feature_id)	|  |
| order_	| Strahler stream order value (obtained from USGS NHD Flowline attributes)	|  |
| S0	| Channel thalweg longitudinal slope	| unitless |
| src_calibrated	| Boolean attribute identifying whether any localized calibration has been applied to the synthetic rating curve	| Boolean |
| To_Node	| Downstream node ID	|  |

***

### rem_zeroed_masked.tif
Relative elevation model raster with pixel values representing the height above nearest drainage (Note: negative values removed and masked to the HUC boundary)

***

### gw_catchments_reaches_filtered_addedAttributes.tif
Raster with pixel values representing the catchment HydroID value

***

### demDerived_reaches_split_points.gpkg
Multipoint layer identifying point locations where stream segments are split based on lake boundaries and input threshold distance.

***

### dem_thalwegCond.tif
Hydro-conditioned digital elevation model raster (i.e. includes pit removal, levee burn-in, thalweg elevation conditioning, etc.)

***

### flowdir_d8_burned_filled.tif
Raster of flow direction from each grid cell to one of its adjacent or diagonal neighbors (D8), calculated using the direction of steepest descent.

***

### user_supplied_n_vals.csv
Here we describe the csv file.

***

###src_full_crosswalked.csv
Here we describe the csv file.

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



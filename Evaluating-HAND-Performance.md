The Cahaba repository includes functionality to evaluate the performance of HAND-derived FIMs using benchmark data derived from comparisons against FEMA BLE and NWS models. The following describes the basic evaluation methodology used in the Cahaba evaluation software.

# Background

Multiple benchmark dataset types and analysis methods allow evaluation of the predictive skill of modeled flood inundation maps (FIMs). The section discusses these benchmark data types and analysis methods in detail.

### Benchmark Data
Evaluation techniques can use event-based or model-based benchmark datasets as appropriate. Some of the event-based benchmark dataset options include, but are not limited to: 

1) Observed high water marks collected after a flood event, 
2) Remotely sensed imagery (optical or synthetic aperture radar are commonly used), 
3) Post-flood damage reports and claims, and 
4) Model-based benchmark datasets. Model-based benchmark datasets can include any modeled FIM of a known quality, such as NWS- and USGS-produced HEC-RAS derived maps at river gages, FEMA Base Level Engineering (BLE) maps, and several others.

### Analysis Methods
Multiple methods exist for the evaluation of FIMs. Some of these methods include, but are not limited to: 

1) Spatial comparisons of inundated area between modeled FIM and benchmark FIM, 
2) Comparison of depth estimates across space between modeled FIM and benchmark FIM,
3) Comparison of modeled FIM to field-collected high water marks, and 
4) Comparison of rating curves between FIM model and benchmark models of a known quality.


# Cahaba Implementation
While a full-scale evaluation effort using all of the aforementioned benchmark datasets and analysis methods is possible, the Cahaba repository currently supports Benchmark Data option 4 and Analysis Method 1, i.e. a spatial comparison between modeled FIM and model-based benchmark data. In Cahaba, this spatial analysis is called the Alpha Test.
## Selected Benchmark Data

### FEMA BLE
FEMA BLE studies use automated methods to develop HEC-RAS hydraulic models that produce flood inundation maps for specified flood magnitudes such as the 100- and 500-year recurrence interval flood. These BLE studies are typically performed on a Hydrologic Unit Code (HUC) 8 watershed scale. BLE models provide  a foundation for more detailed modeling efforts. For example, if a community wants more detailed flood maps, they can upgrade the BLE models to include ground survey data or bridges. BLE flood data is available on the Interagency Flood Risk Management’s (InFRM) Base Flood Elevation viewer (Figure 2). 

For this analysis, FIM evaluation involved comparison against FEMA depth grids (100-year and 500-year) and associated flows for BLE studies throughout Texas, Oklahoma, Arkansas, and New Mexico using the same discharge values with both approaches.

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696781-40b65c84-8e5f-4950-b914-a4a6900efa4f.png width="750">
</p>

<p align="center">
    <em>Figure 1: FEMA BFE viewer contains BLE datasets such as depth grids and model data across the south-central U.S.<em>
</p>


### USGS and NWS Inundation Maps
Results from high quality flood studies  performed on small river segments, typically between 1-10 miles in length, coinciding with select Advanced Hydrologic Prediction Service (AHPS) sites. These studies consisted of a static library of depth grids spanning a wide range of elevation. For example, a site may have inundation maps and grids spanning from an elevation of 100.0 ft to 120.0 ft with an inundation product at each 1 ft interval. Typically, these static libraries spanned across the flood categories (Action, Minor, Moderate, Major) for that site (Figure 3). These datasets were available from two sources, the USGS (for more information see https://fim.wim.usgs.gov/fim) and the NWS (for more information see https://water.weather.gov/ahps/inundation.php).

Generally, flows associated with supplied depth grids were not available, therefore, they were estimated from the rating curve associated with the site. In some instances, the USGS inundation studies did provide flows associated with supplied depth grids and these supplied flows were used in place of the rating curve. Flood maps, corresponding to Action, Minor, Moderate, and Major flood categories were programmatically selected for each site and assessed. It should be noted that not all AHPS sites had depth grids available for evaluation for every flood category. Additionally, some USGS inundation sites and NWS inundation sites were co-located. The USGS and NWS datasets were treated independently as there may have been differences in the associated flows as well as the benchmark grids themselves. For more information on the AHPS evaluation see Appendix A.   

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132696826-45ebb53d-022a-422f-ae54-0ef2de62df24.png width="500">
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

To perform comparisons on a rapid and regional basis, an automated evaluation software system was designed and used to perform the area-based comparisons. This area-based comparison, known hereafter as the Alpha Test, produced FIM inundation maps using the supplied or estimated flows associated with benchmark data, overlaid the FIM-based inundation grids on the benchmark datasets, and produced a contingency raster consisting of all four contingency categories as well as masked areas (Figure 7). It then calculated a range of contingency metrics and recorded them to a CSV file. 

<p align="center">
    <img src=https://user-images.githubusercontent.com/69594899/132701325-a1c85f97-9e90-4a5a-9c38-483413bc50d9.png width="1000">
</p>
<p align="center">
    <em>Figure 7: Example contingency raster creation.<em>
</p>


# Sources

“FEMA Estimated Base Flood Elevation (estBFE) Viewer”, Federal Emergency Management Agency (FEMA), https://webapps.usgs.gov/infrm/estbfe/  (FEMA BLE datasets retrieved from this website)

“Flood Inundation Mapper”, United States Geological Survey (USGS), https://fim.wim.usgs.gov/fim/  (USGS FIM data retrieved via personal correspondence with Nicholas Estes)        

“NOAA Inundation Mapping Locations”, National Oceanic and Atmospheric Administration (NOAA),  https://water.weather.gov/ahps/inundation.php (NWS AHPS inundation maps retrieved from this website)

Sampson, C. C., Smith, A. M., Bates, P. D., Neal, J. C., Alfieri, L., & Freer, J. E. (2015). A high‐resolution global flood hazard model. Water resources research, 51(9), 7358-7381.

Wing, O. E., Sampson, C. C., Bates, P. D., Quinn, N., Smith, A. M., & Neal, J. C. (2019). A flood inundation forecast of Hurricane Harvey using a continental-scale 2D hydrodynamic model. Journal of Hydrology X, 4, 100039.
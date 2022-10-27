# About Inundation Mapping
Inundation Mapping is a growing software repository designed to generate Height Above Nearest Drainage (HAND) grids and synthetic rating curves (SRCs) for use in flood inundation mapping (FIM). Inundation Mapping techniques use and build upon established hydrologic conditioning principles. The Inundation Mapping development project began in early 2020, emphasizing a shift in the HAND dataset production software to use open-source tools and associated software. Inundation Mapping is maintained by a small team of hydrologists, geographers, and software engineers at the NOAA National Water Center, but all are welcome to collaborate.

Inundation Mapping code is consistently being changed and upgraded. The current version is FIM4. It overcomes the catchment boundary issues and introduces generalized main stem (GMS) and Branch Zero to overcome processing speed. The repository is currently undergoing a significant documentation phase and a dependency refactor. Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/docs/CHANGELOG.md) for the latest updates. For stability, we advise using the [latest released version of Inundation Mapping](https://github.com/NOAA-OWP/inundation-mapping/releases). Check out the Inundation Mapping [Quick Facts](https://github.com/NOAA-OWP/inundation-mapping/wiki/Inundation-Mapping-Quick-Facts) or the [Known Issues and Opportunities for Improvement](https://github.com/NOAA-OWP/inundation-mapping/wiki/Known-Shortcomings-and-Opportunities-for-Improvement) pages. Check out the [README](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/README.md) for information on getting started or to see scientific credits and references.

The Inundation Mapping repository includes functionality to evaluate the performance of HAND-derived FIMs using benchmark data derived from comparisons against FEMA BLE, USGS, RAS2FIM, IFC, and NWS models. This page describes the basic evaluation methodology used in the Inundation Mapping evaluation software.

## Generalized Main Steam (GMS)

The GMS configuration derives Level Path Branches via an algorithm the starts at the highest stream order, concatenating back to the 3, and calling that collection a branch. A detailed explanation from the Authors can be found [here.](https://ui.adsabs.harvard.edu/abs/2021AGUFM.H55U0980A/abstract)
The GMS selection routine takes place in the file [derive_level_paths.py](https://github.com/NOAA-OWP/inundation-mapping/blob/dev/src/gms/derive_level_paths.py)

## Branch Zero

Branch Zero is created alongside GMS and can be used to supplement the output of GMS.

<p align="center">
    <img src=https://user-images.githubusercontent.com/97476664/198391052-aa944084-0872-4bdd-bd3c-772546285b1e.png width="650">
</p>

<p align="center">
    <em>Figure 1: Visualization of the change in coverage between GMS and BZ.  <em>
</p>



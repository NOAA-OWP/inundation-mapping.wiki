# About HAND Method
The baseline flood estimation method employed by the National Water Center (NWC) FIM services is based upon the Height Above Nearest Drainage (HAND) method. As explained by Zheng et al. (2018) and Liu et al. (2018), HAND is a geoprocessing technique that converts a Digital Elevation Model (DEM) to a Relative Elevation Model (REM) depicting the elevation of the surrounding terrain above the river to which it drains. HAND was first introduced by Rennó et al. in 2008 and since then has been used to support several geospatial applications around the world.

As seen in Figure 1, HAND is defined as the height of each grid cell with respect to the nearest stream cell it drains to. The HAND value of each grid cell indicates the water depth needed to inundate that cell. The inundated extent corresponding to a given water depth may then be determined by selecting all the cells with a HAND value less than or equal to the given depth.

<p align="center">
    <img src=https://user-images.githubusercontent.com/23247850/244211231-86b63561-5ffd-4f2b-b8d3-694932c939a2.png width="900">
</p>

<p align="center">
    <em>Figure 1: Place holder<em>
</p>
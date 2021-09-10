This page lists some, but not all, of the known issues and opportunities for HAND improvement.

## Known Shortcomings

#### Inability of HAND-Derived FIMs to Overtop Catchment Boundaries
This issue is being addressed by another NWC project (Disaster Supplemental), which seeks to use a Generalized Mainstem Solution (GMS). GMS is similar to the multi-extent configuration used in Cahaba, but with added complexity. This project is a fork of the Cahaba repository and is named [fim_4](https://github.com/NOAA-OWP/fim_4). The GMS solution is expected to be integrated into Cahaba in early 2022.

#### Lack of Channel Bathymetry Data
The 10m currently used by Cahaba does not include a detailed representation of channel bathymetry. When the 10m DEMs were collected, the sensors  could not penetrate the surface water and image the channel bottom. As a result, the water surface elevation at the time of the DEM's collection constitute the elevation values within rivers. This lack of channel bathymetry information often results in an overprediction of flooding by HAND-derived inundation maps, and is most pronounced at lower flows.

#### Synthetic Rating Curves (SRCs)
SRCs are used to interpolate a stage from a discharge value. There are several known shortcomings associated with the 10m HAND-derived SRCs, including a tendency to overpredict stage at low flows (see Lack of Channel Bathymetry Data). To combat this issue, there is an ongoing effort within Cahaba to estimate and represent bathymetry in the SRCs.

#### Lack of Confidence in Channel/Floodplain Roughness (Manning N)
Manning's Equation is used to convert modeled streamflow values into stage values, which are then applied to the HAND grid to yield a flood inundation map. This equation is very sensitive to Manning N, used most commonly as a value approximation of channel and floodplain roughness. Because roughness is dynamic across space and time, with features appearing and disappearing with increasing distance from the channel, and with seasonal changes in vegetation, it is very difficult to settle on a Manning N value that yields consistently good performance.

Some of the ongoing efforts to optimize Manning N include, but are not limited to:
* A multi N approach, where different N values are used in different parts of the channel
* Using Manning N values established by studies of landcover
* Real-time Manning N adjustments using priori knowledge or observed FIM boundaries by FIM users

#### Thalweg "Notch" Resulting from Longitudinal Elevation Drops
In hydroconditioning, DEMs are treated so that thalwegs elevations are forced to decrease in the downstream direction. Occasionally, a large thalweg drop is encountered and the following thalweg pixel elevations may be unrealistically lower than its adjacent pixel elevations. There are some checks to protect against some of this behavior, but it is still a [lingering issue](https://github.com/NOAA-OWP/cahaba/issues/303).

## Opportunities for Improvement

#### LiDAR Testing
Future Cahaba work seeks to experiment with HAND production using LiDAR, where available. LiDAR testing will likely begin in late 2021 or early 2022.

#### Code Optimization
In general, the Cahaba codebase is modular and relatively computationally efficient. But there is always room for improvement. Furthermore, with an eye towards future LiDAR development, we expect that some of the existing Cahaba code will need to be refactored to handle the larger LiDAR datasets.


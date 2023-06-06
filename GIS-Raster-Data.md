# Details of survey maps

A total of 8 survey maps were georeferenced in GIS (as of 28-04-2023). You can find the list [here](https://github.com/UnitoAssyrianGovernance/GISRasters/issues/1)

The maps cover the area of the so-called Samaria and Manasseh Hill regions, roughly from Harish to the NW and Mehola to the NE to Na'ama to the SE and Qibya to the SW, for a total of roughly 3842 km^2.

All the maps were originally published using the same reference system: EPSG 28193 (Palestine 1923 / Israeli CS Grid). This reference system uses the "Cassini Soldner Grid" (also known as "Old Israel Grid"), which was superseded in 1994 by the introduction of the Israel Transverse Mercator Grid (ITM, or "new Israel grid"). The old grid and reference system are still used e.g. in hiking maps, cadastral and planning applications.

See these resources for more details of the ICS Grid and reference system:
- [epsg.io](https://epsg.io/28193)
- [Younis 2020](https://doi.org/10.2478/bgeo-2020-0008)
- [Zvika Ben Haim Coordinate Conversion Platform](https://zvikabenhaim.appspot.com/software/ITM/) 

The ICS Grid is not very accurate per se, and for survey maps where the grid was not available (Zertal-Mirkam 2016), sites location accuracy should not be considered high.

In the ICS grid, by convention, when the ICS northing exceeds a value of 1,000,000, the leading 1 is dropped. This happened on all the maps we georeferenced, see below how this was accounted for in the process.

# Georeferencing process

All the maps were georeferenced in QGIS (Version 3.30) using, when possible, the grids provided by the maps themselved. Given the leading 1 dropping for the Northin coordinates, and that the maps grid only displayed three digits, these assumptions were made when inputting the coordinates on the grid points (in bold what appears on the maps axis):
- x = **193**000.0
- y = 1**147**000.0

All the maps were georeferenced using a Polynomial 2 transformation (see [QGIS Documentation](https://docs.qgis.org/testing/en/docs/user_manual/working_with_raster/georeferencer.html?highlight=georeferencer#available-transformation-algorithms)) with a Nearest Neighbour resampling method. Ground control points (GCPs) number was variable and depending on the map size, but high enough (between 8-10 to 22) to keep the residual error below 0.3. OSM Israel Biking and Hiking maps were used for orientation when necessary. All the maps, to avoid issues, were georeferenced to the EPSG 28193 (Palestine 1923 / Israeli CS Grid) reference system.
Details of the georeferencing data for all the maps are as follows (with also the indication of whether the publications contained a general site map of just single-periods maps):

- **Zertal 2004**
  - No complete survey map, but only single-period maps. The maps had coordinates at the sides but no grid. After extracting the images from the PDF, a grid was manually drawn for each map on Affinity Designer and then each single map was georeferenced.
  - We could not copy the same GCPs between maps because these were saved into the PDF at different size. Thus each GCP had to be retaken manually for each map.
  - A total of **17** maps.
  - 8 GCPs per map.
  - Variable residual error with a maximum of 0.3.
- **Zertal 2008**
  - No complete survey map, but only single-period maps. The maps had coordinates at the sides but no grid. The maps were not recognised as images by the PDF, thus a screenshot had to be taken for each map. A grid was manually drawn for each map on Affinity Designer and then each single map was georeferenced.
  - We could not copy the same GCPs between maps because these were saved into the PDF at different size. Thus each GCP had to be retaken manually for each map.
  - A total of **17** maps.
  - 11 GCPs per map.
  - Variable residual error with a maximum of 0.4.
- **Zertal-Mirkam 2016**
  - No complete survey map, but only single-period maps. The maps had no coordinates at all. The maps were not recognised as images by the PDF, thus a screenshot had to be taken for each map. In order to georeference the map, we used site location provided by the site description in the publication. Thus the GCPs were taken at the point location for the sites.
  - A total of **14** maps.
  - A minimum of 22 GCPs were taken for each map when possible at regular spacing and trying to cover all the areas of the map, in some cases (Chalcolitic, EBA, MBA, LBA) we used all the sites on the map since they were less than 22.
  - Variable residual error with a maximum of 0.4
- **Zertal-Bar 2017**
  - Complete survey map with grid divided in two overlapping pages. No coordinates are present on the map. Pages were joined in Affinity Photo first and the map was then partially overlapped with the one by Zertal-Bar 2019 in order to determine the coordinates for the grid (together with OSM Israel Hiking Map). The grid was then drawn on Affinity Designer. The map was finally georeferenced as a whole
  - 9 GC9 GCPs
  - Residual error: 0.15
- **Zertal-Bar 2019**
  - Complete survey map with coordinate grid divided in two overlapping pages. Pages were joined in Affinity Photo first and then the map was georeferenced as a whole.
  - 8 GCPs
  - Residual error: 0.20
- **Bar-Zertal 2021**
  - Complete survey map with coordinate grid divided in two overlapping pages. Pages were joined in Affinity Photo first and then the map was georeferenced as a whole.
  - 24 GCPs
  - Residual error: 0.02
- **Bar-Zertal 2022**
  - Complete survey map with coordinate grid divided in two overlapping pages. Pages were joined in Affinity Photo first and then the map was georeferenced as a whole.
  - 19 GCPs
  - Residual error: 0.03
- **Finkelstein et. al 1997**
  - Complete survey map with coordinate grid provided as a whole. No additional elaboration was required. A folding was present on the scanned image.
  - 28 GCPs
  - Residual error 0.25

All this process, even with some difficulties allowed for a good overlap of the respective coordinate grids between different publications and can be considered satisfiying for the need of this project. Future enhancement are not excluded, of course.

# Pitfalls of georeferenced data

In general the ICS grid is not the most accurate grid. During the georeference process, while coordinate grid provide a certain amount of certainty, less accurate are the maps that were georeferenced individually, as slight differences between the GCPs might be present. The maps from Zertal-Mirkamm 2016 should be considered the less accurate, due to the way we had to process them.
Another thing to note is that in Zertal 2004, 2008, and Zertal-Mirkam 2016, not all periods were mapped, thus we are also cross-checking the maps data with the site inventory in order to avoid missing entire periods.

# How to use the raster repository

Until kart provides full support for raster data (https://github.com/koordinates/kart/issues/794), the repository host a geopackage with all the raster data inside. In order to use them simply clone the repo using this command in the terminal `git clone https://github.com/UnitoAssyrianGovernance/GISRasters.git` or download the gpkg from [this link](https://github.com/UnitoAssyrianGovernance/GISRasters/raw/main/rasters.gpkg).

# Elevation Data

We also processed elevation data for our research area. In particular, we used [Nasadem2020](https://lpdaac.usgs.gov/products/nasadem_hgtv001/), an improvement over SRTM dem. All the specifications are the same as the [SRTM 1 Arc-Second Global](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-digital-elevation-shuttle-radar-topography-mission-srtm-1?qt-science_center_objects=0#qt-science_center_objects).
We processed a DEM and an Hillshade.

Due to their size (~450MB for DEM and ~250MB for the hillshade) we will not host these on github, to avoid forcing people to use git lfs. For the moment they are hosted on fighsare and accessible with [this private link](https://figshare.com/s/13f631d50eee121c4126).
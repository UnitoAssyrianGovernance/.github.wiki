# Naming Conventions

# GIS

## CRS

The CRS used throghout the project for all the layers within the project area is:

- WGS 84 / UTM zone 36N 

In case of layers that span outside the utm zone (such as background layers, see below), the CRS was kept as default at: WGS 84 / EPGS:4326

## Naming conventions for gis layers
- Background elements (e.g. naturalearth data, cities, lakes, modern features) -> basemap_LAYERNAME
- Context data related to the project (e.g. project area, satellite image coverage, ecc.) -> context_LAYERNAME
- Original or derivate archaeological data (e.g. point dataset of archeological sites, polygons) -> archaeo_LAYERNAME

NOTE: Fields inside the attribute tables have the first letter capitalized. In case of more than one words, convention is `CamelCase`.

# Archaeological Periodisation
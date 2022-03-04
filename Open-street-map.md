## OSM
Open street map data are very important for the whole project. 
We used extensively the Addon BlenderGIS, but also created some custom functions. 


## Elevation data
The Elevation - operator in Blender-GIS was altered by adding a server API-key, that became mandatory since year 2022 for fetching elevation data.
Also, when importing the elevation data and applying it to the surface ( Mapnik map) the default value was changed to a lower resolution ( so that my Laptop could cope with the 3d scene ).
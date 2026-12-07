Project: Introduction to QGIS: Module 5 - Geoprocessing: Population within 1km of metro station

Course: Spatial Thoughts – Introduction to QGIS

Data sources: Open Street Map



Description: Objective is to determine how many people living within 1 km of a metro station using vector data from OSM

Outputs: Image and PDF with digitized lakes and legend

Skills learned:

* place OSM Standard as base map and open bangalore.json for city boundary vector
* get OSM metro station data using OSM Quick Services Plugin, from Quick OSM selection in 'Vector' tab
* get tag information from: https://wiki.openstreetmap.org/wiki/Map\_features
* use quick query in Quick OSM to get railway stations in Bangalore and download into project, only selecting the nodes/points
* filter out railway stations operated by Metro Station
* clean attribute table by deleting fields to leave only two features (OSM ID and FID) using delete field tool
* change CRS to UTM to create a buffer of 1km

  * find Bangalore UTM through: https://mangomap.com/robertyoung/maps/69585/what-utm-zone-am-i-in-#
  * reproject bangalore station layer to UTM 43N
* use buffer tool to select 1 km buffer with 'dissolve result' selected to merge the buffer result (instead of having individual buffers around each point)
* once buffer obtained, because population data is in 4326 CRS, reproject buffer layer back to 4326
* upload bangalore pubs geopackage and extract pubs within 1 km buffer using extract by location tool and selecting 'intersecting with' buffer layer
* use zonal stats analysis to determine population count within the 1km buffer zone. This takes the population raster layer and counts the pixels within the 1km buffer as the value in each pixel is the sum of people in that pixel
* use zonal statistics tool with input layer as buffer layer and raster layer as population bangalore
* select only 'sum' for sum column and then view attribute table showing only sum of population within the 1 km buffer
* looking at Isochrones from ORS plugin to get a more realistic understanding of walking distance from a station - isochrones considers presence of lakes, highways, etc where people can't walk


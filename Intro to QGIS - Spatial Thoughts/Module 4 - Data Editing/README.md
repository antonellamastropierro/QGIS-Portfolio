Project: Introduction to QGIS: Module 4 - Data Editing: Digitizing Bangalore Lakes

Course: Spatial Thoughts – Introduction to QGIS

Data sources: Open Street Map, Historic Map of Bangalore



Description: Objective is to determine which lakes have been lost, partially lost, or still exist in Bangalore

Outputs: Image and PDF with digitized lakes and legend

Skills learned:

* creating a new multipolygon layer to enter data into an attribute table using 'create layer' 'Geopackage layer'

  * the table contained 2 features: name (text) and status (integer)
* creating polygons over the lakes using the snapping tool (to automatically pull cursor to existing points/edges/intersections) and toggle editing (to turn editing mode on) and then selecting 'add polygon feature'
* making the FID uneditable, and associating the 'status' feature with a significance (i.e. status 1 = healthy)
* learning how to make one feature from two separate components using the 'add part' tool in the advanced digitizing toolset.

  * I.E. a lake split by a highway
* learning how to creating holes in a polygon using the 'add ring' tool in the advanced digitizing toolset

  * I.E. lake with islands
* This is the reason that 'multipolygon' was selected as the geometry type for the layer instead of 'polygon'
* coloring the lakes based on their status by selecting the 'categorized' color coding in the 'layer styling' and attaching it to the 'status' feature. Then selecting 'classify' and hand selecting the colors for each status.




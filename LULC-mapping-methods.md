# Land-use/land-cover version 1

Land use/land cover mapping of urban surfaces. This page documents the methods used to generate the LULC Version 1 maps for the SSC U.S. cities (November 28, 2023). LULC Version 2 methods will be slightly modified. LULC data is generated in the local State Plane coordinate system for U.S. cities. Urban area boundaries are from the 2020 U.S. Decennial Census. 

[Google Earth Engine App](https://wri-datalab.earthengine.app/view/land-use-land-cover) to explore the data.

## Datasets
* Open Street Maps
* [ESA Worldcover](https://esa-worldcover.org/en)
* [WRI Urban Land Use](https://www.sciencedirect.com/science/article/pii/S0198971522001612?via%3Dihub)
* [Global Human Settlement Layer Average Net Building Height](https://ghsl.jrc.ec.europa.eu/ghs_buH2023.php)

## Methods
1. Create a bounding box of the city geometry, buffer by 804.672 m (half a mile), and create a covering grid (currently 0.15° x 0.15°) and select only the gridcells that intersect with the city geometry. These are the tile extents.

2. The remaining steps are repeated for each grid cell. Buffer the gridcell by 100 m so that there will be overlap between the tiles and create an Earth Engine (ee) object.

3. ESA Worldcover

   - Load the ESA Worldcover data in Earth Engine ('ESA/WorldCover/v200'), reclassify, reproject to the local state plane epsg, and download at a 1-m resolution to match LULC.

| Combined LULC category  | Value | Original ESA category |
| ------------- | ------------- | ------------- |
| NoData  | 0  | ND  |
| Green  | 1  | Tree, Shrubland, Grassland, Cropland  |
| Built up  | 2  | Built up  |
| Barren  | 3  | Barren  |
| Water  | 4  | Snow/ice, Permanent water bodies, Herbaceous wetland, Mangroves  |

4. Public open space
   - Download the open space data from OSM. Downloads were timing out so the package retry was used to handle exceptions. Combine polygons and multipolygons and rasterize to match the ESA raster with a LULC value of 10. 

| OSM Key  | OSM Value | 
| ------------- | ------------- | 
| "leisure"  | "pitch", "park", "garden", "playground", "nature_reserve", "golf_course", "common", "dog_park", "recreation_ground", "disc_golf_course" |
| "boundary" | "protected_area", "national_park", "forest_compartment", "forest" |

5. Water
   - Download the water data from OSM. Combine polygons and multipolygons and rasterize to match the ESA raster with a LULC value of 20.

| OSM Key  | OSM Value | 
| ------------- | ------------- | 
| "water" | |
| "natural" | "water" |
| "waterway" | |

6. Roads
   - Download the roads data from OSM. Values from  [TagInfo](https://taginfo.openstreetmap.org/keys/highway#values).    Chosen based on description, excluding footways, etc. Values w/o descriptions not included. Use only line geometries.
   - Get the average number of lanes per highway class. For roads that do not have the a value for lanes, use the ceiling of the class average. Buffer the roads by the number of lanes * 3.048 m (10 ft) ([urban road width in U.S.](https://nacto.org/publication/urban-street-design-guide/street-design-elements/lane-width/#:~:text=wider%20lane%20widths.-,Lane%20widths%20of%2010%20feet%20are%20appropriate%20in%20urban%20areas,be%20used%20in%20each%20direction)). Parking and other non-travel lane road uses currently are not considered and show be addressed.
   - Rasterize to match the ESA raster with a LULC value of 30.

| OSM Key  | OSM Value | 
| ------------- | ------------- | 
| highway | "residential", "service", "unclassified", "tertiary", "secondary", "primary", "turning_circle", "living_street", "trunk", "motorway", "motorway_link", "trunk_link", "primary_link", "secondary_link", "tertiary_link", "motorway_junction", "turning_loop", "road", "mini_roundabout", "passing_place", "busway" |


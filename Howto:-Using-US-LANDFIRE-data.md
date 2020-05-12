# Howto: Using US LANDFIRE data

This wiki page describes how to set up your QGIS installation to import terrain data from the US [LANDFIRE](https://landfire.gov/) program, and export it to a [NIST FDS](https://pages.nist.gov/fds-smv/) case file for wildfire numerical simulation.

[LANDFIRE](https://landfire.gov/) (Landscape Fire and Resource Management Planning Tools) is a shared program between the wildland fire management programs of the US Department of Agriculture Forest Service and US Department of the Interior, providing landscape scale geo-spatial products to support cross-boundary planning, management, and operations in the US.

## Install the tools

After installing the [QGIS application](https://www.qgis.org/) on your computer (FIXME link to howto), add the [QGIS2FDS](https://github.com/firetools/qgis2fds) plugin (FIXME link to howto).

## Link datasources from LANDFIRE

Then link the LANDFIRE datasources to QGIS as follows.

First, launch QGIS.

![QGIS start](images/QGIS-start.png)

Open the `Layer > Data Source Manager` menu and choose the `WCS` panel. Click on the `New` button to create a new connection. Enter the following information in the panel, as explained in [https://landfire.gov/data_access.php](https://landfire.gov/data_access.php):

> Name: `Landfire CONUS LF 2.0.0`
>
> URL: `https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_200/MapServer/WCSServer`

Then click `OK`.

![QGIS create new WCS connection](images/QGIS-create-new-WCS.png)

Repeat the same procedure for the following WMS connection:

> Name: `Landfire CONUS Topographic`
>
> URL: `https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_other/MapServer/WCSServer`

If you need data from Alaska or Hawaii create the relevant WCS connections in the same way.

Then close the `Data source manager` dialog.

## Open a new project

Now, open a new empty project, then set its [CRS (Coordinate reference system)](https://en.wikipedia.org/wiki/Spatial_reference_system) to `WGS84 - EPSG:4326` for simplicity.

Click on the `Project > Properties` menu, and select the `CRS` panel.

The [WGS84 CRS](https://en.wikipedia.org/wiki/World_Geodetic_System) offers latitude-longitude coordinates and is very popular on the web.

![QGIS project choose CRS](images/QGIS-project-choose-CRS.png)

## Add datasources to your project

It is time to add the linked datasources to your empty project:

* a digital elevation model layer,
* the terrain landuse,
* a human-readable basemap.

### DEM Layer (Digital elevation model)

A [digital elevation model](https://en.wikipedia.org/wiki/Digital_elevation_model) is a 3D representation of a terrain's surface, created from a terrain's elevation data.

Open the `Browser > WCS > Landfire CONUS Topographic` list and drag-and-drop the `US_DEM2016` data to the `Layers` panel of your project. An US map appears in the project `map canvas`.

![QGIS dem layer](images/QGIS-dem-layer.png)

Now, let's set it up.

Right-click on its name to open its properties: `US_DEM2016 > Properties`.

In the `US_DEM2016 > Properties > Source` panel set the right [CRS (Coordinate reference system)](https://en.wikipedia.org/wiki/Spatial_reference_system) for the `US_DEM2016` layer: `NAD83/Conus Albers - EPSG:5070`.

All LANDFIRE data sources for the [Conus](https://en.wikipedia.org/wiki/Contiguous_United_States) region are projected with this same CRS `NAD83/Conus Albers - EPSG:5070` coordinate reference system (See: [LANDFIRE FAQ](https://landfire.gov/faq.php?faq_id=274&sort_id=1)).

![QGIS dem layer properties source](images/QGIS-dem-layer-properties-source.png)

![QGIS dem layer select CRS](images/QGIS-dem-layer-select-CRS.png)

In the `US_DEM2016 > Properties > Simbology` panel choose `Render type > Hillshade` to improve its appearance.

![QGIS dem layer properties symbology](images/QGIS-dem-layer-properties-symbology.png)

If the US map in the `map canvas` of your project disappeared, just zoom in one of your layers using the `View > Zoom to Layer` menu.

### Landuse layer

To predict the potential behavior and effects of wildland fire, a surface fire behavior and fire effects model is needed. Such model describes the fuelbed inputs such as load, bulk density, fuel particle size, heat content, and moisture of extinction. Different kinds of fuel models are used in fire science (See: [Joe H. Scott Robert E. Burgan, Standard Fire Behavior Fuel Models](https://www.fs.fed.us/rm/pubs/rmrs_gtr153.pdf)).

In this example, we are going to add a [13 Anderson Fire Behavior Fuel Model (FBFM13)](https://www.landfire.gov/fbfm13.php) landuse layer, that can be used as input to Rothermel's surface fire behavior and spread model.

Open the `Browser > WCS > Landfire CONUS LF 2.0.0` list and drag-and-drop the `US_200FBFM13` data to the `Layers` panel of your project.

As already done for the DEM layer, set its CRS to `NAD83/Conus Albers - EPSG:5070`.

Then let's change its appearance to the same style as LANDFIRE maps. In the `US_200FBFM13 > Properties > Simbology` panel choose `Style > Load Style` and load the `Landfire FBFM13.qml` style. The file is available in the `QGIS2FDS > Styles` directory of the QGIS2FDS plugin, or at [this link](https://github.com/firetools/qgis2fds/tree/master/styles) of its GitHub repository. This style applies the right color to each of the 13 Anderson fuel models. 

If you want to see both the elevation and the landuse layers, set `Blending mode > Multiply` in the same `US_200FBFM13 > Properties > Simbology` panel.

![QGIS landuse layer properties symbology](images/QGIS-landuse-layer-properties-symbology.png)

By zooming in and panning to the right location, here is a view of landuse and elevation of the Golden Gate area in San Francisco, California.

![QGIS Golden Gate landuse](images/QGIS-Golden-Gate-landuse.png)

### OpenStreetMap layer

To facilitate the navigation on the map canvas, you can add an [OpenStreetMap](https://www.openstreetmap.org/) basemap layer to your project.

Open the `Browser > XYZ Tiles` list and drag-and-drop the `OpenStreetMap` datasource to the `Layers` panel of your project.

If you want to add other basemaps (eg. Google Maps, ...), install the [QuickMapServices QGIS plugin](https://nextgis.com/blog/quickmapservices/) and follow its instructions.

Play with the `OpenStreetMap > Properties > Simbology` panel to obtain such a nice view of the Golden Gate area in San Francisco, California.

![QGIS Golden Gate OSM](images/QGIS-Golden-Gate-OSM.png)

## Export the terrain to an FDS case

All is ready for exporting to an FDS case.

Double click on the `Export to NIST FDS > Export terrain` tool on the `Processing Toolbox` panel. Then fill in the required data in the QGIS2FDS main panel:

![QGIS main panel](QGIS2FDS-main-panel.png)

Here is some guidance:

* `FDS Case identificator (CHID)`: the name of the FDS case and of the terrain. This string is used as FDS case filename and as `HEAD` and `GEOM` namelist identificators.

* `Save in folder`: this is the destination folder of all the exported files.

* `Terrain Extent`: here you can specify the geographic extent of the exported terrain on the map canvas. You can choose the extent of one of the existing layers, the map canvas extent or select the extent with the cursor on the map canvas. The terrain extent is specified in a comment in the FDS case file (FIXME).

* `DEM Layer`: select the layer containing the digital elevation model of the terrain, in this case `US_DEM2016`.

* `Landuse Layer`: select the layer describing the landuse of the terrain, in this case `US_FBFM13`.

* `Landuse Layer Type`: specify the type of data contained in the landuse layer, in this case we are using the [`Landfire FBFM13` data dictionary](https://www.landfire.gov/DataDictionary/f13.pdf) that expresses the fuel models with integer numbers in the range 0-99. Other options are offered for different landuse descriptions (eg. CIMA Propagator dataset for Italy).

* `Domain Origin`: specify the geographic location of the origin of the FDS case reference system. If not set, the terrain extent centroid is used. The domain origin location is added to the `MISC` namelist in the FDS case file.

* `Fire Origin`: specify the geographic location of fire ignition. In not set, the domain origin is used. At the location of the fire ignition QGIS2FDS applies a squared `VENT` patch on the terrain in the FDS case file.












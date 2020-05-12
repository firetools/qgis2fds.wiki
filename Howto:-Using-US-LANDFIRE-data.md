# Howto: Using US LANDFIRE data in FDS

## What is LANDFIRE

[LANDFIRE](https://landfire.gov/), Landscape Fire and Resource Management Planning Tools, is a shared program between the wildland fire management programs of the US Department of Agriculture Forest Service and US Department of the Interior, providing landscape scale geo-spatial products to support cross-boundary planning, management, and operations.

LF's mission is to provide a common data set of vegetation and wildland fire/fuels information for fire management planning and analysis. Their website provides data and links to LF data.

## Install the tools

Install the [QGIS application](https://www.qgis.org/) on your computer (FIXME link to howto), then install the [QGIS2FDS](https://github.com/firetools/qgis2fds) plugin (FIXME link to howto).

## Import data from LANDFIRE

First, launch QGIS and open a new empty project.

Open the `Layer > Data Source Manager` and choose the `WCS` panel. Click on `New` to create a new connection. Enter the following information in the panel, as explained in [https://landfire.gov/data_access.php](https://landfire.gov/data_access.php):

> Name: `Landfire CONUS LF 2.0.0`
>
> URL: `https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_200/MapServer/WCSServer`

Then click `OK`.

![QGIS create new WCS connection](FIXME)

Repeat the same procedure for the following WMS connection:

> Name: Landfire CONUS Topographic
>
> https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_other/MapServer/WCSServer

If you need data from Alaska or Hawaii create the relevant WCS connections in the same way.

Then close the `Data source manager` dialog.

## Add datasources to your project

### DEM Layer (Digital elevation model)

A [digital elevation model](https://en.wikipedia.org/wiki/Digital_elevation_model) is a 3D representation of a terrain's surface, created from a terrain's elevation data.

Open the `Browser > WCS > Landfire CONUS Topographic` list and drag-and-drop the `US_DEM2016` data to the `Layers` panel of your project. An US map appears in the project `map canvas`.

![QGIS dem layer](FIXME)

Now, let's set it up.

Right-click on its name to open its properties: `US_DEM2016 > Properties`.

In the `US_DEM2016 > Properties > Source` panel set the right [CRS (Coordinate reference system)](https://en.wikipedia.org/wiki/Spatial_reference_system) for the `US_DEM2016` layer: `NAD83/Conus Albers - EPSG:5070`.

All LANDFIRE data sources for the [Conus](https://en.wikipedia.org/wiki/Contiguous_United_States) region are projected with this same CRS `NAD83/Conus Albers - EPSG:5070` coordinate reference system (See: [LANDFIRE FAQ](https://landfire.gov/faq.php?faq_id=274&sort_id=1)).

![QGIS dem layer properties source](FIXME)

![QGIS dem layer select CRS](FIXME)

In the `US_DEM2016 > Properties > Simbology` panel choose `Render type > Hillshade` to improve its appearance.

![QGIS dem layer properties symbology](FIXME)

If the US map in the `map canvas` of your project disappeared, just zoom in one of your layers using the `View > Zoom to Layer` menu.

### Landuse layer

To predict the potential behavior and effects of wildland fire, a surface fire behavior and fire effects model is needed. Such model describes the fuelbed inputs such as load, bulk density, fuel particle size, heat content, and moisture of extinction. Different kinds of fuel models are used in fire science (See: [Joe H. Scott Robert E. Burgan, Standard Fire Behavior Fuel Models](https://www.fs.fed.us/rm/pubs/rmrs_gtr153.pdf)).

In this example, we are going to add a [13 Anderson Fire Behavior Fuel Model (FBFM13)](https://www.landfire.gov/fbfm13.php) landuse layer, that can be used as input to Rothermel's surface fire behavior and spread model.

Open the `Browser > WCS > Landfire CONUS LF 2.0.0` list and drag-and-drop the `US_200FBFM13` data to the `Layers` panel of your project.

As already done for the DEM layer, set its CRS to `NAD83/Conus Albers - EPSG:5070`.

Then let's change its appearance to the same style as LANDFIRE maps. In the `US_200FBFM13 > Properties > Simbology` panel choose `Style > Load Style` and load the `Landfire FBFM13.qml` style. The file is available in the `QGIS2FDS > Styles` directory of the QGIS2FDS plugin, or at [this link](https://github.com/firetools/qgis2fds/tree/master/styles) of its GitHub repository. This style applies the right color to each of the 13 Anderson fuel models. 

If you want to see both the elevation and the landuse layers, set `Blending mode > Multiply` in the same `US_200FBFM13 > Properties > Simbology` panel.

![QGIS landuse layer properties symbology](FIXME)

By zooming in and panning to the right place, here is a view of landuse and elevation of the Golden Gate area in San Francisco, California.

![QGIS Golden Gate](FIXME)

## OpenStreetMap layer

To facilitate the navigation on the map canvas, you can add an [OpenStreetMap](https://www.openstreetmap.org/) basemap layer to your project.

Open the `Browser > XYZ Tiles` list and drag-and-drop the `OpenStreetMap` datasource to the `Layers` panel of your project.

Play with the `OpenStreetMap > Properties > Simbology` panel to obtain such a nice view of the Golden Gate area in San Francisco, California.

![QGIS Golden Gate OSM](FIXME)

If you want to use other basemaps (eg. Google Maps, ...), install the [QuickMapServices QGIS plugin](https://nextgis.com/blog/quickmapservices/) and follow its instructions.

## Export to NIST FDS










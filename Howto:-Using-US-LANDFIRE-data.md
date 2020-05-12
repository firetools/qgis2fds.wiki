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

![QGIS create new WCS connection](test)

Repeat the same procedure for the following WMS connection:

> Name: Landfire CONUS Topographic
>
> https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_other/MapServer/WCSServer

If you need data from Alaska or Hawaii create the relevant WCS connections in the same way.

Then close the `Data source manager` dialog.

## Add data layers to your project

### DEM Layer (Digital elevation model)

A [digital elevation model](https://en.wikipedia.org/wiki/Digital_elevation_model) is a 3D representation of a terrain's surface, created from a terrain's elevation data.

Open the `Browser > WCS > Landfire CONUS Topographic` and drag-and-drop the `US_DEM2016` data to the `Layers` panel of your project. An US map appears in the project `map canvas`.

Right-click on its name to open its properties: `US_DEM2016 > Properties`.

In the `Source` panel set the right [CRS (Coordinate reference system)](https://en.wikipedia.org/wiki/Spatial_reference_system) to `NAD83/Conus Albers - EPSG:5070`, as stated in




### Landuse layer



## Add the OpenStreetMap basemap layer to your project



If you want to use other basemaps, install the [QuickMapServices QGIS plugin](https://nextgis.com/blog/quickmapservices/).










# Howto: Using US LANDFIRE data in FDS

## What is LANDFIRE

[LANDFIRE](https://landfire.gov/), Landscape Fire and Resource Management Planning Tools, is a shared program between the wildland fire management programs of the US Department of Agriculture Forest Service and US Department of the Interior, providing landscape scale geo-spatial products to support cross-boundary planning, management, and operations.

LF's mission is to provide a common data set of vegetation and wildland fire/fuels information for fire management planning and analysis. Their website provides data and links to LF data.

## Install the tools

Install the [QGIS application](https://www.qgis.org/) on your computer (FIXME link to howto).
Then install the [QGIS2FDS](https://github.com/firetools/qgis2fds) plugin (FIXME link to howto).

## Import data from LANDFIRE

First, launch QGIS and open a new empty project.

Open the `Layer > Data Source Manager` and choose the `WMS/WMTS` panel. Click on `New` to create a new connection. In the panel enter the following information, taken from [https://landfire.gov/data_access.php](https://landfire.gov/data_access.php):

> Name: Landfire CONUS LF 2.0.0
>
> URL: https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_200/MapServer/WCSServer`

Then click `OK`.

![QGIS create new WMS](test)








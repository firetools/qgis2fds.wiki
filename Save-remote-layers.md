> :information_source: Updated to qgis2fds 2.0.x

This wiki page describes how to save remote raster data to local storage.

## Save your remote layers locally

The layers you added to the `Layers` panel of your project while working on the [Quickstart](Quickstart) example are links to remote data services.

If your network connection is down or the remote server is offline, that data becomes unavailable.
Furthermore some servers have a limit on the amount of data that you are allowed to download.

To prevent such issues, you can download the required portion of the remote layer data to your local storage. This is also useful when you want to reuse a larger local subset in several exports.

Right-click the layer name in the `Layers` panel and choose `Export > Save As…`. In the `Save Raster Layer as…` dialog:

* choose `Raw data` as the output mode, so numeric elevation or landuse values are saved instead of rendered colors;
* select `GeoTIFF` as the format and set the file name to a convenient location;
* keep the source coordinate reference system;
* choose the extent of the saved data, a little larger than your presumed working area to stay on the safe side;
* leave the layer resolution unchanged;
* enable `Add saved file to map`.

![](p/save-layer/QGIS-export-layer-to-disk.png)

When you click `OK`, QGIS downloads the requested data and adds the new local raster to the project. Set its appearance as you did with the remote layers in the [Quickstart](Quickstart) example.

In `Export FDS case`, select the new raster as the `DEM layer` or `Landuse layer`. Save the QGIS project if you want that selection to be retained.

> This procedure is intended for numeric data services such as the LANDFIRE WCS layers. Do not use background tile layers such as OpenStreetMap or Google Maps as DEM or landuse inputs, and always follow the data provider's terms of use.

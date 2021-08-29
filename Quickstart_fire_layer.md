
### Create the fire layer and add a polygon to it

The polygons of the fire layer represent burned areas and active fire lines.

Click on the menu entry `Layer > Create Layer > New Shapefile Layer`. You will be presented with the `New Shapefile Layer` dialog, which will allow you to define a new vector layer.

![](images/QGIS-new_shapefile-layer.png)

Click `...` for the File name field. A save dialog will appear. Navigate to the directory where you want to save the new datafiles and save your new layer as `fire.shp`.

Set `Polygon` from the `Geometry type` drop down menu.

After clicking `OK` the new layer should appear in your `Layers panel`.

![](images/QGIS-add-poly.png)

Select the new `fire` layer, then drag it to the top. Click on the `Toggle Editing` ![](images/QGIS-toggle-editing-button.png) button in the toolbar.

If you can’t find this button, check that the `Digitizing Toolbar` is enabled. There should be a check mark next to the `View > Toolbars > Digitizing` menu entry.

As soon as you are in edit mode, you will see that some digitizing tools have become active: ![](images/QGIS-vertex-tool-button.png) and ![](images/QGIS-capture-polygon-button.png).

Notice that the layer `fire` in the `Layers panel` now has the pencil icon, indicating that it is in edit mode.

Now click on the `Add Polygon Feature` ![](images/QGIS-capture-polygon-button.png) button to begin adding a fire polygon.

Place the points by clicking on the map. After placing your last point, right click to finish drawing the polygon. This will finalize the feature and show you the `Attributes` dialog.

Click `OK`, and you have created the first fire polygon. Add more if you want to test them.

When exported, by default the terrain covered by the polygon is set to be a burned area, and its borders are ignited, like this:

![](images/QGIS-fire-poly.png) > ![](images/QGIS-fire-poly-export.png) 

If you want to add single ignition points, just draw very small polygons like this:

![](images/QGIS-small-fire-poly.png) > ![](images/QGIS-small-fire-poly-export.png) 

Other advanced and flexible uses of the fire layer are explained in more detail in this [page](FIXME). 

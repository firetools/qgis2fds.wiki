
## Step 3: Prepare the right landuse type *.csv file

The `US_200F13_20` landuse layer that you just linked is a raster data source that describes the vegetation fuel bed inputs. Each type of fuel is associated to an unique integer value, as you can see in [its attribute data dictionary](https://landfire.gov/DataDictionary/LF200/LF2016Remap_F13.pdf).

To translate these integer values to the appropriate FDS boundary conditions, the qgis2fds plugin uses the `landuse type file` that associates the values of the attribute data dictionary to the related `FDS SURF` namelist.

The `landuse type file` is a [comma-separated values file (*.csv)](https://en.wikipedia.org/wiki/Comma-separated_values) that has an header row and two columns containing: the attribute value and the related `SURF` namelist string. For example:

```
landuse,SURF
0,"&SURF ID='NA' RGB=255,255,255 /"
1,"&SURF ID='A01' RGB=255,254,212 VEG_LSET_FUEL_INDEX=1 /"
2,"&SURF ID='A02' RGB=255,253,102 VEG_LSET_FUEL_INDEX=2 /"
...
99,"&SURF ID='Barren' RGB=133,153,156 /"
1000,"&SURF ID='Ignition' VEG_LSET_IGNITE_TIME=0. COLOR='RED'" /
1001,"&SURF ID='Burned' RGB=20,20,20 /"
```

Some preconfigured files for common landuse choices are available in [this directory](https://github.com/firetools/qgis2fds/tree/master/landuse_types) of the qgis2fds package.
 
You can customize your boundary conditions for your use case or input data with [Libreoffice Calc](https://www.libreoffice.org/) or [MS Office Excel](https://www.office.com/).

Beware that:
* the two last lines should always contain the `Ignition` and `Burned` boundary conditions with any unique indexes; in fact they are used by the fire layer algorithm;
* the `SURF ID`s of the FDS boundary conditions should be unique as well.

### Create the fire layer and add a polygon to it

The polygons of the fire layer represent burned areas and active fire lines.

Click on the menu entry `Layer > Create Layer > New Shapefile Layer`. You will be presented with the `New Shapefile Layer` dialog, which will allow you to define a new vector layer.

![](images/QGIS-new_shapefile-layer.png)

Click `...` for the File name field. A save dialog will appear. Navigate to the directory where you want to save the new datafiles and save your new layer as `fire.shp`.

Set `Polygon` from the `Geometry type` drop down menu.

After clicking `OK` the new layer should appear in your `Layers panel`.

![](images/QGIS-add-poly.png)

Select the new `fire` layer, then drag it to the top. Click on the `Toggle Editing` ![](images/QGIS-toggle-editing-button.png) button in the toolbar. As soon as you are in edit mode, you will see that some digitizing tools have become active: ![](images/QGIS-vertex-tool-button.png) and ![](images/QGIS-capture-polygon-button.png). If you cannot find these buttons, check that the `Digitizing Toolbar` is enabled. There should be a check mark next to the `View > Toolbars > Digitizing` menu entry.

Notice that the layer `fire` in the `Layers panel` now has the pencil icon, indicating that it is in edit mode.

Now click on the `Add Polygon Feature` ![](images/QGIS-capture-polygon-button.png) button to begin adding a fire polygon. Place the points by clicking on the map. After placing your last point, right click to finish drawing the polygon. This will finalize the feature and show you the `Attributes` dialog. Click `OK`, and you have created the first fire polygon. Add more if you want to test them.

When exported, the terrain covered by the polygon is set to be a burned area and its borders are ignited by default, like this:

![](images/QGIS-fire-poly.png) > ![](images/QGIS-fire-poly-export.png) 

If you want to add single ignition points, just draw very small polygons like this:

![](images/QGIS-small-fire-poly.png) > ![](images/QGIS-small-fire-poly-export.png) 

Other advanced and flexible uses of the fire layer are explained in more detail in this [page TODO](FIXME). 

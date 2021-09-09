### Create the fire layer and add a polygon to it

The polygons of the fire layer export burned areas and active fire lines to the FDS case.

Click on the menu entry `Layer > Create Layer > New Shapefile Layer` and you will be presented with the `New Shapefile Layer` dialog, which allows you to create a new vector layer.

![](images/QGIS-new_shapefile-layer.png)

Click on `...`, navigate to the project directory and save your new layer as `fire.shp`. Then set `Polygon` from the `Geometry type` drop down menu.

After clicking `OK` the new layer should appear in your `Layers panel`.

![](images/QGIS-add-poly.png)

Select the new `fire` layer, then drag it to the top. Click on the `Toggle Editing` ![](images/QGIS-toggle-editing-button.png) button in the toolbar. As soon as you are in edit mode, you will see that some digitizing tools have become active: ![](images/QGIS-vertex-tool-button.png) and ![](images/QGIS-capture-polygon-button.png). If you cannot find these buttons, check that the `Digitizing Toolbar` is enabled. There should be a check mark next to the `View > Toolbars > Digitizing` menu entry.

Notice that the layer `fire` in the `Layers panel` now has the pencil icon, indicating that it is in edit mode.

Now click on the `Add Polygon Feature` ![](images/QGIS-capture-polygon-button.png) button to begin adding a fire polygon. Place the points by clicking on the map. After placing your last point, right click to finish drawing the polygon. This will finalize the feature and show you the `Attributes` dialog. Click `OK`, and you have created the first fire polygon. Add more if you want to test them.

When exported, the terrain covered by the polygon is set to be a `Burned` area and its borders are set to `Ignition` by default, like this:

![](images/QGIS-fire-poly.png) becomes ![](images/QGIS-fire-poly-export.png) 

If you want to add single ignition points, just draw very small polygons like this:

![](images/QGIS-small-fire-poly.png) becomes ![](images/QGIS-small-fire-poly-export.png) 

If an ignition point is not getting created, move slightly its small polygon towards the center point of a DEM layer pixel.

Other advanced and flexible uses of the fire layer are explained in more detail in this [page TODO](FIXME). 

## Step 3: Get and customize the landuse type *.csv file

The `US_200F13_20` landuse layer that you just linked is a raster data source that describes the vegetation fuel bed inputs. Each type of fuel is associated to an unique integer value, as you can see in [its attribute data dictionary](https://landfire.gov/DataDictionary/LF200/LF2016Remap_F13.pdf).

To translate these integer values to the appropriate FDS boundary conditions, the qgis2fds plugin uses the `Landuse type file` that associates the values of the attribute data dictionary to the related `FDS SURF` namelist.

The `Landuse type file` is a [comma-separated values file (*.csv)](https://en.wikipedia.org/wiki/Comma-separated_values) that has an header row and two columns containing:

* the attribute value,
* and the related `SURF` namelist string.

For example:

```python
landuse,SURF
0,"&SURF ID='NA' RGB=255,255,255 /"
1,"&SURF ID='A01' RGB=255,254,212 VEG_LSET_FUEL_INDEX=1 /"
2,"&SURF ID='A02' RGB=255,253,102 VEG_LSET_FUEL_INDEX=2 /"
...
99,"&SURF ID='Barren' RGB=133,153,156 /"
1000,"&SURF ID='Ignition' VEG_LSET_IGNITE_TIME=0. COLOR='RED'" /
1001,"&SURF ID='Burned' RGB=20,20,20 /"
```

Some preconfigured files for common landuse choices are available in [this directory](https://github.com/firetools/qgis2fds/tree/master/landuse_types) of the qgis2fds package. You can customize the boundary conditions for your use case with [Libreoffice Calc](https://www.libreoffice.org/) or [MS Office Excel](https://www.office.com/), and export it to the `*.csv` format.

Beware that:

* the two last lines of the file should always contain the `Ignition` and `Burned` boundary conditions with any unique indexes, as they are used by the fire layer algorithm;
* the `SURF ID`s of the FDS boundary conditions should be unique as well, or FDS will complain.

## Step 4: Create the wind *.csv file

The `Wind file` specifies the data that is exported within the `WIND` namelist and its `RAMP`. This file is another [comma-separated values file (*.csv)](https://en.wikipedia.org/wiki/Comma-separated_values) with an header row and three columns containing:

* simulated time in seconds,
* wind speed in m/s,
* and wind direction in degrees.

For example:

```python
Time,Speed,Direction
0,2,45
180,5,90
360,10,135
```

You can create the `Wind file` using [Libreoffice Calc](https://www.libreoffice.org/) or [MS Office Excel](https://www.office.com/) with your weather data, and export it to the `*.csv` format.

### Set exporting parameters

Here is some guidance on each parameter:

* `FDS Case identificator (CHID)`: the name of the FDS case. This string is used as FDS case filename and as `HEAD` and `GEOM` namelist identificator `ID`s.

* `Save in folder`: this is the destination folder of all the exported files of the FDS case. You can also use a relative path as `./fds`.

* `Terrain Extent`: here you can specify the geographic extent of the exported terrain on the map canvas. By clicking on  `...` you can choose the extent of one of the existing layers, the map canvas extent, or select the extent with the cursor on the map canvas.

* `DEM Layer`: select the layer containing the digital elevation model of the terrain, in this case it is `US_DEM2016`.

* `Landuse Layer`: select the layer describing the landuse of the terrain, in this case it is `US_200F13_20`.

* `Landuse type *.csv file`: specify the `Landuse type file` that you copied and customized in a previous step.

* `Fire layer`: select the vector layer containing polygons of ignited and burned areas, in this case it is named `fire`.

* `Wind *.csv file`: specify the `Wind file` you created that contains your `WIND` data.

There are also some **advanced parameters**:

* `Domain Origin`: specify the geographic location of the origin of the FDS case reference system. Note that if you click on the `...` button to the right of the `Domain Origin` field then you can use your mouse to click on the location within the scene (you may have to move the `Export terrain` dialog first). If not set, the terrain extent centroid is used. The domain origin location is added to the `MISC` namelist in the FDS case file.

* `DEM Layer sampling factor`: if the DEM Layer is too dense, set this factor to 2 or more to downsample it. On the other hand set it to 0.5 if you want to double the triangulation density.

* `Texture Layer`: select the layer that should be exported as terrain texture. If this is not set, the current map canvas view is exported.

* `Texture Layer pixels size`: set the resolution of the texture map.  A larger value is coarser resolution.  We suggest using values around 10 meters per pixel. Higher resolution images may not load from the texture layer provider (eg. OpenStreetMap or Google Maps) and this will cause the terrain export to time out.
    
* `Max number of FDS MESHes`: set the maximum number of `MESH`es that are splitting the domain; this is used to allow parallel calculation.
    
* `Desired FDS MESH cell size (in meters)`: set the `MESH` cell size, calculating `IJK` accordingly.


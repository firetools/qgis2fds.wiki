This wiki page describes how to set up your QGIS installation to import terrain data from the US [LANDFIRE](https://landfire.gov/) program, and export it to a [NIST FDS](https://pages.nist.gov/fds-smv/) case file for wildfire numerical simulation.

You can download the `golden_gate.gqs` example file created in this example from [here](https://github.com/firetools/qgis2fds/tree/master/verification/golden_gate). The file can be used to export to FDS any other terrain from the whole US.

> [LANDFIRE](https://landfire.gov/) (Landscape Fire and Resource Management Planning Tools) is a shared program between the wildland fire management programs of the US Department of Agriculture Forest Service and US Department of the Interior, providing landscape scale geo-spatial products to support cross-boundary planning, management, and operations in the US.

## Install the tools

After installing the [QGIS application](https://www.qgis.org/) on your computer, add the [qgis2fds](https://github.com/firetools/qgis2fds) plugin. [Here](Installing-qgis2fds) is how to do that.

If you are completely new to geographic information systems (GIS), I suggest the following interesting reads, before starting:

* [A gentle introduction to GIS](https://docs.qgis.org/3.10/en/docs/gentle_gis_introduction/index.html);

* [QGIS User Guide](https://docs.qgis.org/3.10/en/docs/user_manual/index.html).

![QGIS start](images/QGIS-start.png)

## Link datasources from LANDFIRE

First of all, let's link the LANDFIRE datasources to QGIS.

Launch QGIS and open the `Layer > Data Source Manager` menu. Choose the `WCS` panel and click on the `New` button to create a new connection.

![QGIS create new WCS connection](images/QGIS-create-new-WCS.png)

Enter the following information in this panel:

> Name: `Landfire CONUS LF 2.0.0`
>
> URL: `https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_200/MapServer/WCSServer`

Then click `OK`.

Repeat the same procedure for this new WMS connection as well:

> Name: `Landfire CONUS Topographic`
>
> URL: `https://landfire.cr.usgs.gov/arcgis/services/Landfire/US_other/MapServer/WCSServer`

At the end close the `Data Source Manager`.

The detail regarding these and other LANDFIRE WCS servers are available at the [data access page](https://landfire.gov/data_access.php)).

## Open a new project

After opening a new empty project, set its [CRS (Coordinate Reference System)](https://en.wikipedia.org/wiki/Spatial_reference_system) to `WGS84 - EPSG:4326` for simplicity. Click on the `Project > Properties` menu, and select the `CRS` panel.

> A coordinate reference system (CRS) is a coordinate-based local, regional or global system used to locate geographical entities. Such a system defines a specific map projection, as well as transformations between different spatial reference systems.
> The [WGS84 CRS](https://en.wikipedia.org/wiki/World_Geodetic_System) offers latitude-longitude coordinates and is very popular on the web.

![QGIS project choose CRS](images/QGIS-project-choose-CRS.png)

Add a Source CRS to the **Datum Transformations** (click the green plus "+" symbol) for `NAD83/Conus Albers - EPSG:5070`.  Type `NAD83/Conus Albers - EPSG:5070` into the Filter field.  Select `NAD83/Conus Albers - EPSG:5070` and Apply and click OK.

![QGIS add datum transformation](images/QGIS-CRS_Conus_Albers.png)

## Add datasources to your new project

It is time to add some of the linked datasources to your new empty project:

* a digital elevation model layer,
* the terrain landuse,
* a human-readable basemap.

### Add a DEM layer (Digital elevation model)

A [digital elevation model](https://en.wikipedia.org/wiki/Digital_elevation_model) is a 3D representation of a terrain's surface, created from a terrain's elevation data.

Open the `Browser > WCS > Landfire CONUS Topographic` list and drag-and-drop the `US_DEM2016` data to the `Layers` panel of your project. An US map appears in the project `map canvas`.

![QGIS dem layer](images/QGIS-dem-layer.png)

Now, let's setup this layer configuration.

Right-click on its name to open its properties: `US_DEM2016 > Properties`.

In the `US_DEM2016 > Properties > Source` panel set the right coordinate reference system layer, that is `NAD83/Conus Albers - EPSG:5070`.

> All LANDFIRE data sources for the [Conus](https://en.wikipedia.org/wiki/Contiguous_United_States) region are projected with this same coordinate reference system (See: [LANDFIRE FAQ](https://landfire.gov/faq.php?faq_id=274&sort_id=1)).

![QGIS dem layer properties source](images/QGIS-dem-layer-properties-source.png)

In the `US_DEM2016 > Properties > Simbology` panel choose `Render type > Hillshade` to improve its appearance.

![QGIS dem layer properties symbology](images/QGIS-dem-layer-properties-symbology.png)

If the US map in the `map canvas` of your project disappeared, just zoom in one of your layers using the `View > Zoom to Layer` menu.

### Add a landuse layer

> To predict the potential behavior and effects of wildland fire, a surface fire behavior and fire effects model is needed. Such model describes the fuelbed inputs such as load, bulk density, fuel particle size, heat content, and moisture of extinction. Different kinds of fuel models are used in fire science (See: [Joe H. Scott Robert E. Burgan, Standard Fire Behavior Fuel Models](https://www.fs.fed.us/rm/pubs/rmrs_gtr153.pdf)).

In this example, we are going to add landuse layer offering the [13 Anderson Fire Behavior Fuel Model (FBFM13)](https://www.landfire.gov/fbfm13.php). The FBFM13 can be used as input to Rothermel's surface fire behavior and spread model.

Open the `Browser > WCS > Landfire CONUS LF 2.0.0` list and drag-and-drop the `US_200FBFM13` data to the `Layers` panel of your project. Then, as already done for the DEM layer, set its CRS to `NAD83/Conus Albers - EPSG:5070`.

Let's change the appearance of the landuse layer to the same style as LANDFIRE maps. In the `US_200FBFM13 > Properties > Simbology` panel choose `Style > Load Style` and load the `Landfire FBFM13.qml` style. The file is available in the `qgis2fds > Styles` directory of the qgis2fds plugin, or at [this link](https://github.com/firetools/qgis2fds/tree/master/styles) of its GitHub repository. This style applies the right color to each of the 13 Anderson fuel models. 

If you want to see both the elevation and the landuse layers, set `Blending mode > Multiply` in the same `US_200FBFM13 > Properties > Simbology` panel.

![QGIS landuse layer properties symbology](images/QGIS-landuse-layer-properties-symbology.png)

By zooming in and panning to the right location, here is a view of landuse and elevation of the Golden Gate area in San Francisco, California.

![QGIS Golden Gate landuse](images/QGIS-Golden-Gate-landuse.png)

### Add the OpenStreetMap layer

To facilitate the navigation on the map canvas, you can add an [OpenStreetMap](https://www.openstreetmap.org/) basemap layer to your project.

Open the `Browser > XYZ Tiles` list and drag-and-drop the `OpenStreetMap` datasource to the `Layers` panel of your project.

If you want to add other basemaps (eg. Google Maps, ...), install the [QuickMapServices QGIS plugin](https://nextgis.com/blog/quickmapservices/) and follow its instructions.

Play with the `OpenStreetMap > Properties > Simbology` panel to obtain such a nice view of the Golden Gate area.

![QGIS Golden Gate OSM](images/QGIS-Golden-Gate-OSM.png)

## Export the terrain to an FDS case

All is ready for exporting the selected terrain to an FDS case.

### Fill-in the details

Double click on the `Export to NIST FDS > Export terrain` tool on the `Processing Toolbox` panel.

![QGIS tool](images/QGIS-tool.png)

Then fill in the required informations in the qgis2fds main panel:

![QGIS main panel](images/QGIS-main-panel.png)

Here is some guidance on each parameter:

* `FDS Case identificator (CHID)`: the name of the FDS case and of the terrain. This string is used as FDS case filename and as `HEAD` and `GEOM` namelist identificators.

* `Save in folder`: this is the destination folder of all the exported files.

* `Terrain Extent`: here you can specify the geographic extent of the exported terrain on the map canvas. You can choose the extent of one of the existing layers, the map canvas extent or select the extent with the cursor on the map canvas. The terrain extent is specified in a comment in the FDS case file in UTM CRS.

* `DEM Layer`: select the layer containing the digital elevation model of the terrain, in this case it is `US_DEM2016`.

* `DEM Layer sampling rate`: if the DEM Layer is too dense, set to 2 or more to downsample it.

* `Landuse Layer`: select the layer describing the landuse of the terrain, in this case it is `US_FBFM13`.

* `Landuse Layer Type`: specify the type of data contained in the landuse layer, in this case we are using the [`Landfire FBFM13` data dictionary](https://www.landfire.gov/DataDictionary/f13.pdf) that expresses the fuel models with integer numbers in the range 0-99. Other options are offered for different landuse descriptions (eg. CIMA Propagator dataset for Italy).

* `Domain Origin`: specify the geographic location of the origin of the FDS case reference system. If not set, the terrain extent centroid is used. The domain origin location is added to the `MISC` namelist in the FDS case file.

* `Fire Origin`: specify the geographic location of fire ignition. In not set, the domain origin is used. At the location of the fire ignition qgis2fds applies a squared `VENT` patch on the terrain in the FDS case file.

* `Texture Layer`: select the layer that should be exported as terrain texture. If this is not set, current map canvas view  at displayed density is exported.

In this example, I choose the Slacker Hill top as domain origin, and a close point south of it as fire origin.

![QGIS origins](images/QGIS-Golden-Gate-hills.png)

### Running the qgis2fds plugin

After clicking on the `Run` button, the QGISFDS plugin starts crunching numbers.

![QGIS running](images/QGIS-running-panel.png)

### Exporting process

Here is a short description of the phases of the export process:

* first, qgis2fds creates a grid of points over the `DEM Layer`, using the same orientation and its pixel density; for each of these points, the plugin samples the elevation values from the `DEM Layer` and the landuse from the `Landuse Layer`;

* then it reprojects the grid of points to the locally optimized [UTM coordinate reference system](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system);

> The UTM system provides a constant distance relationship anywhere on the map, while in angular coordinate systems, like latitude and longitude, the distance covered by a degree of longitude differs as you move towards the poles and only equals the distance covered by a degree of latitude at the equator. The UTM system allows the coordinate numbering system to be tied directly to a distance measuring system. And all UTM coordinates are measured in meters. 

* the reprojected points are used as centers of quad faces that entirely fill the chosen terrain extent; the quad faces are split into triangles and the landuse values are assigned as their FDS boundary condition.

### Results

At the end of the process, a working FDS case file is written to disk.

![GEdit](images/QGIS-FDS-file.png)

The file contains all it needs to run smoothly in FDS without modification. But, of course, it needs specific customization. This can be accomplished in [BlenderFDS](http://www.blenderfds.org), the free and open source user interface for FDS.

![BlenderFDS Golden Gate](images/BlenderFDS-Golden-Gate.png)

A temporary layer of the sampled points is created in the QGIS project. This layer can be removed, if not needed.

![QGIS sampling grid](images/QGIS-sampling-grid.png)

The case directory contains the textured image of the terrain, too. The image can be projected by Smokeview over the terrain, instead of the colors of the boundary conditions, to facilitate the interpretation of the wildfire simulation results. qgis2fds exports the current visualization of the `Map Canvas` as textured image. By adding other layers, as Google Maps satellite view, a realistic texture can be easily generated.

![QGIS exported files](images/QGIS-exported-files.png)

### Running FDS

Running the FDS solver on the unmodified created case, the Smokeview setup is performed.

![QGIS running FDS](images/QGIS-running-FDS.png)

By opening the case in Smokeview, you can appreciate the result of your hard work. Here are the Golden Gate terrains, with and without the automatically created texture applied.

![QGIS smokeview texture](images/QGIS-smokeview-texture.png)

![QGIS smokeview bc](images/QGIS-smokeview-bc.png)

## Final thought

The qgis2fds plugin is a small open source contribution to the protection of our beloved planet from wildfires, and from the climate emergency.

 ![Golden Gate](images/Golden-Gate.jpg)
> :information_source: Updated to qgis2fds 2.0.x

This page explains, step by step, how to create a QGIS project called `golden_gate`, and export a working [NIST Fire Dynamics Simulator (FDS)](https://pages.nist.gov/fds-smv/) input for a wildfire simulation. Starting from an empty project, you will add remote [LANDFIRE](https://landfire.gov/) elevation and fuel-model data, draw the simulation extent and a simple fire polygon, define the surface and wind data, and run the qgis2fds exporter.

The result is similar to the [Golden Gate reference case](https://github.com/firetools/qgis2fds/tree/master/assets/cases/golden_gate_remote), but this guide teaches you how to create the case yourself.

> [LANDFIRE](https://landfire.gov/) (Landscape Fire and Resource Management Planning Tools) is a shared program of the wildland-fire management programs of the US Department of Agriculture and the US Department of the Interior. It provides landscape-scale geospatial products for planning, management, and operations in the United States.

> [NIST FDS](https://pages.nist.gov/fds-smv/) is a large-eddy simulation code for low-speed flows, with an emphasis on smoke and heat transport from fires. FDS is developed through an international collaboration led by the US National Institute of Standards and Technology.

## Before starting

You should already have:

- QGIS installed;
- qgis2fds installed and enabled, see [Install](Install) if needed;
- internet access to the LANDFIRE WCS services and OpenStreetMap;
- permission to create files in a folder of your choice.

FDS and Smokeview are needed only for Step 7, when you run and visualize the exported case.

If you are completely new to geographic information systems (GIS), these introductions are useful:

- [A gentle introduction to GIS](https://docs.qgis.org/4.2/en/docs/gentle_gis_introduction/);
- [QGIS User Guide](https://docs.qgis.org/4.2/en/docs/user_manual/).

> For now, the screenshots on this page are kept from the original quickstart. The current QGIS and qgis2fds may use slightly different colors, icons, layer names, or dialog layouts. Follow the names and values written in this guide whenever a screenshot differs.

## Overview of the procedure

To predict potential wildland-fire behavior, FDS needs more than the terrain slope. It also needs a surface fire-behavior model describing fuel-bed properties such as fuel load, bulk density, particle size, thermal properties, and moisture.

For this reason, you will link two LANDFIRE data sources to QGIS:

- a digital elevation model (DEM), which represents the terrain elevation;
- a landuse raster containing the vegetation fuel-model classes.

> Fire science uses several families of fuel models. See [Scott and Burgan, Standard Fire Behavior Fuel Models](https://www.fs.usda.gov/rm/pubs/rmrs_gtr153.pdf) for an introduction. This example uses the 13 Anderson Fire Behavior Fuel Models (F13), which can be used as input to Rothermel's surface-fire spread model.

> A QGIS project is composed of geographic data layers. Every layer has a coordinate reference system (CRS), and the project has its own CRS. A CRS defines how coordinates correspond to positions on Earth. QGIS transforms layers into the project CRS while drawing them, so layers stored in different CRSs can appear in the correct position together.

Following this quickstart, you will add elevation, landuse, a terrain extent, and a fire polygon to one new QGIS project. qgis2fds will then transform the chosen extent to a suitable local metric CRS, align a square terrain grid to it, sample the rasters, build FDS meshes, and write the FDS case for you.

To facilitate navigation on the map canvas, you can also add an [OpenStreetMap](https://www.openstreetmap.org/) basemap below the terrain layers.

At this point, all is ready for exporting a selected parcel of terrain to an FDS case.

So, let's start.

## Step 1: Link LANDFIRE data sources to QGIS

Launch QGIS.

![QGIS start window](p/quickstart/QGIS-start.png)

Open `Layer > Data Source Manager`, select the `WCS` panel, and click `New` to create a connection.

![Creating a WCS connection](p/quickstart/QGIS-create-new-WCS.png)

Create the **elevation** connection with these values:

| Field | Value |
| :-- | :-- |
| Name | `LANDFIRE CONUS Topography` |
| URL | `https://edcintl.cr.usgs.gov/geoserver/landfire_wcs/conus_topo/wcs` |

Click `OK`, then create the **fuel-model** connection with these values:

| Field | Value |
| :-- | :-- |
| Name | `LANDFIRE CONUS Data` |
| URL | `https://edcintl.cr.usgs.gov/geoserver/landfire_wcs/conus_2025/wcs` |

These WCS services supply the numeric raster values that qgis2fds needs for elevation and fuel classification.

The two connections remain available in the QGIS `Browser` panel for your future projects.

> For further details or updated links to LANDFIRE data services, visit the [LANDFIRE website](https://landfire.gov/) and open its data-access section.

> Sometimes a LANDFIRE WCS server is temporarily unavailable. You can download equivalent data for the US area from the [LANDFIRE viewer](https://www.landfire.gov/viewer/) and drag the downloaded `.tif` files into the QGIS project.

## Step 2: Create the case directories and QGIS project

First, create this directory structure in a writable location:

```text
golden_gate/
├── FDS/
├── layers/
└── sheets/
```

Store local raster and vector layer files in `golden_gate/layers`. Store the surface catalog and wind CSV files in `golden_gate/sheets`. qgis2fds will write the generated simulation files to `golden_gate/FDS`.

In QGIS, choose `Project > New`. Then choose `Project > Save As`, open the `golden_gate` folder, and save the project as:

```text
golden_gate.qgz
```

Saving the project now is important: relative paths such as `./FDS` will be resolved from this folder.

Set the project CRS before adding the case layers. Open `Project > Properties`, select `CRS`, search for `EPSG:5070`, and select `NAD83 / Conus Albers (EPSG:5070)`. The current project CRS is displayed near the lower-right corner of the QGIS window.

This CRS is suitable for displaying the LANDFIRE CONUS layers. QGIS will transform layers stored in other CRSs on the fly. During export, qgis2fds independently chooses the appropriate local UTM CRS for metric terrain and FDS coordinates.

Click `OK` and save the project again.

![Selecting EPSG:5070](p/quickstart/QGIS-dem-layer-select-CRS.png)

## Step 3: Populate the new QGIS project with data layers

### Add the digital elevation model layer

In the `Browser` panel, expand `WCS > LANDFIRE CONUS Topography`. Find `LF2020_Elev_CONUS` and add it to the project, for example by dragging it into the `Layers` panel. A grayscale map of the contiguous United States should appear.

![LANDFIRE elevation layer](p/quickstart/QGIS-dem-layer.png)

Right-click `LF2020_Elev_CONUS` in the `Layers` panel and choose `Properties`. Select `Source` in the side panel. If its CRS is not already correct, use the CRS selection button, represented by ![Set layer CRS](p/quickstart/mActionSetProjection.png).

![Elevation layer source properties](p/quickstart/QGIS-dem-layer-properties-source.png)

Search for `EPSG:5070` and select `NAD83 / Conus Albers (EPSG:5070)`, then click `OK`.

![Selecting EPSG:5070](p/quickstart/QGIS-dem-layer-select-CRS.png)

> Use this operation only to assign the CRS declared by the service. Do not use it to attempt a convertion of raster values into a different CRS. qgis2fds performs the required reprojection during export.

If QGIS opens a `Select Transformation` window, accept the default recommended transformation unless your organization requires a specific datum transformation.

![Selecting a coordinate transformation](p/quickstart/QGIS-select-transformations.png)

To make the DEM easier to read, download [`DEM layer style.qml`](https://raw.githubusercontent.com/firetools/qgis2fds/master/assets/styles/DEM%20layer%20style.qml) from the qgis2fds `assets/styles` directory and save it directly in the `golden_gate` folder. Open `Layer Properties > Symbology`, choose `Style > Load Style`, and select the downloaded file. The style displays the numeric elevation raster as shaded terrain.

You may set `Blending mode` to `Multiply` if you want other layers to remain visible below the hill shading.


![Hillshade symbology for the DEM](p/quickstart/QGIS-dem-layer-properties-symbology.png)

Click `OK`. If the map is no longer visible, right-click the layer and choose `Zoom to Layer`.

### Add the landuse layer

In the `Browser` panel, expand `WCS > LANDFIRE CONUS Data`. Add `LF2025_FBFM13_CONUS` to the project. Confirm in its properties that its CRS is `NAD83 / Conus Albers (EPSG:5070)`.

The raster values identify the 13 Anderson fuel models and several non-fuel land-cover classes. The colors shown by QGIS do not affect the numeric values exported to FDS, but a categorized style makes the map much easier to understand.

Download [`Landfire F13 layer style.qml`](https://raw.githubusercontent.com/firetools/qgis2fds/master/assets/styles/Landfire%20F13%20layer%20style.qml) and save it directly in the `golden_gate` folder. In `Layer Properties > Symbology`, choose `Style > Load Style` and select that file.

You may set `Blending mode` to `Multiply` if you want other layers to remain visible below the fuel colors.

![Loading the LANDFIRE fuel-model style](p/quickstart/QGIS-landuse-layer-properties-symbology.png)

Save the QGIS project to retain the DEM and landuse styles in the case. These `.qml` files change only how QGIS displays the layers; they do not modify raster values or affect the FDS export.

You can now zoom and pan towards the Golden Gate and Marin Headlands area in California.

![LANDFIRE elevation and landuse around the Golden Gate](p/quickstart/QGIS-Golden-Gate-landuse.png)

### Add the OpenStreetMap basemap

In the `Browser` panel, expand `XYZ Tiles` and add `OpenStreetMap` to the project. Its normal CRS is `WGS 84 / Pseudo-Mercator (EPSG:3857)`; QGIS transforms it for display automatically.

Move OpenStreetMap below the other layers. Adjust layer visibility, opacity, and blending until roads and landmarks help you choose the study area.

![OpenStreetMap blended with the terrain layers](p/quickstart/QGIS-Golden-Gate-OSM.png)

> If you are curious, [This Wikipedia page](https://en.wikipedia.org/wiki/Web_Mercator_projection) explains why this CRS is a very good choice for web maps but not for other applications.

> If you want to add other basemaps (eg. Google Maps, ...), enable the [QuickMapServices](https://nextgis.com/blog/quickmapservices/) QGIS plugin and follow its instructions.

### Create the terrain extent layer

qgis2fds needs a polygon layer whose complete bounding box defines the terrain to export.

Choose `Layer > Create Layer > New GeoPackage Layer` and create the following layer in `golden_gate/layers`:

| Setting | Value |
| :-- | :-- |
| File name | `.../golden_gate/layers/Extent.gpkg` |
| Table name | `Extent` |
| Geometry type | `Polygon` |
| CRS | `WGS 84 (EPSG:4326)` |

No custom fields are required.

After clicking `OK`, the new `Extent` layer should appear in your `Layers` panel. Select and drag the new extent layer above the other layers so that it stays visible.

![A new polygon layer in the Layers panel](p/quickstart/QGIS-add-poly.png)

Select the `Extent` layer, and click `Toggle Editing` ![Toggle Editing button](p/quickstart/QGIS-toggle-editing-button.png). The digitizing tools become active, including the vertex tool ![Vertex tool](p/quickstart/QGIS-vertex-tool-button.png) and the add-polygon tool ![Add Polygon Feature button](p/quickstart/QGIS-capture-polygon-button.png). If these buttons are hidden, enable the right toolbar: `View > Toolbars > Digitizing`.

Click `Add Polygon Feature` ![Add Polygon Feature](p/quickstart/QGIS-capture-polygon-button.png). Draw one simple polygon: left-click each vertex and right-click to finish. Accept the automatically created identifier, save the edit, and stop editing.

Give the layer a color you like, and a transparent fill so the map remains visible.

> See [QGIS documentation](https://docs.qgis.org/) for more guidance on how to create and edit a layer 

### Create the fire layer and add a simple polygon

Choose `Layer > Create Layer > New GeoPackage Layer` again. Create:

| Setting | Value |
| :-- | :-- |
| Filename | `.../golden_gate/layers/Fire.gpkg` |
| Table name | `Fire` |
| Geometry type | `Polygon` |
| CRS | `WGS 84 (EPSG:4326)` |

No custom fire fields are required.

After clicking `OK`, the new `Fire` layer appears in the `Layers` panel. Select and drag the new fire layer above the other layers so that it stays visible.

Add and save another polygon feature, as you did for the extent layer.

By default, qgis2fds assigns the fire polygon interior to the `Burned` surface and a one-terrain-cell perimeter to the `Ignition` surface:

![A fire polygon before export](p/quickstart/QGIS-fire-poly.png) becomes ![Burned interior and ignition perimeter after export](p/quickstart/QGIS-fire-poly-export.png)

A very small polygon can be used to select only a small number of terrain cells:

![A very small fire polygon](p/quickstart/QGIS-small-fire-poly.png) becomes ![The classified terrain cell](p/quickstart/QGIS-small-fire-poly-export.png)

qgis2fds classifies terrain cells from their center points. If a very small polygon produces no ignition cell, move or enlarge the polygon until it contains a terrain-cell center.

Save the QGIS project.

## Step 4: Get and customize the landuse type CSV file

The `LF2025_FBFM13_CONUS` raster stores an integer class for each source pixel. qgis2fds needs a surface catalog that maps every integer class to an FDS `SURF` namelist.

Download [`Landfire F13 landuse type.csv`](https://raw.githubusercontent.com/firetools/qgis2fds/master/assets/landuse_types/Landfire%20F13%20landuse%20type.csv) and save it in the `golden_gate/sheets` directory with that exact filename.

The file is a [comma-separated values file](https://en.wikipedia.org/wiki/Comma-separated_values) with a header and two columns:

- the integer landuse value;
- the complete corresponding FDS `SURF` namelist.

For example:

```csv
landuse,SURF
0,"&SURF ID='NA' RGB=255,255,255 /"
1,"&SURF ID='A01' RGB=255,254,212 VEG_LSET_FUEL_INDEX=1 /"
2,"&SURF ID='A02' RGB=255,253,102 VEG_LSET_FUEL_INDEX=2 /"
...
99,"&SURF ID='Barren' RGB=133,153,156 /"
1000,"&SURF ID='Ignition' VEG_LSET_IGNITE_TIME=0. COLOR='RED' /"
1001,"&SURF ID='Burned' RGB=20,20,20 /"
```

The penultimate row defines the polygon perimeter (`Ignition`) and the final row defines the polygon interior (`Burned`). Keep these two rows last and in this order.

You may later customize the FDS surfaces for a specific study, but ensure that:

- every landuse integer is unique;
- every FDS `SURF ID` is unique;
- every landuse value present in the sampled raster has a matching row;
- each row contains a syntactically complete FDS namelist line as `&SURF ... /`.

For this first case, use the downloaded file without modification.

## Step 5: Create the wind CSV file

The wind file defines the data exported to the FDS `WIND` namelist and its ramps. Create a plain-text file named `wind.csv` in the `golden_gate/sheets` directory with this content:

```csv
Time,Speed,Direction
0,2,45
180,5,90
360,10,135
```

The columns contain:

- simulation time in seconds;
- wind speed in metres per second;
- wind direction in degrees.

Times must be finite and strictly increasing. Duplicate wind times are invalid because FDS ramp coordinates must be unique. Wind speeds cannot be negative.

> You may use a text editor, LibreOffice Calc, or another spreadsheet application, but make sure the saved format is CSV rather than a spreadsheet workbook.

## Step 6: Export the terrain to an FDS case

Open the `Processing Toolbox`, expand the `NIST FDS` provider, and double-click `Export FDS case`.

![qgis2fds in the Processing Toolbox](p/quickstart/QGIS-tool.png)

The following screenshot shows the original parameter dialog. The current qgis2fds dialog is organized by the same purpose, but the parameter table below is authoritative.

![qgis2fds export parameters](p/quickstart/QGIS2FDS-Export_terrain_parameters.png)

Enter these values:

| Parameter | QGIS label | Value | Meaning |
| :-- | :-- | :-- | :-- |
| `chid` | `FDS case identifier (CHID)` | `golden_gate` | FDS case identifier and output filename prefix |
| `fds_path` | `FDS case folder` | `./FDS` | Output folder, relative to `golden_gate.qgz` |
| `extent_layer` | `Domain extent layer` | `Extent` | Polygon layer whose bounds define the terrain |
| `pixel_size` | `Terrain resolution (m)` | `10` | Square terrain-pixel size in metres |
| `origin` | `FDS domain origin (defaults to extent centroid)` | leave empty | Use the extent centroid as X=0, Y=0 in FDS |
| `dem_layer` | `DEM layer` | `LF2020_Elev_CONUS` | Remote elevation coverage |
| `landuse_layer` | `Landuse layer` | `LF2025_FBFM13_CONUS` | Remote F13 fuel-model coverage |
| `landuse_type_filepath` | `Landuse type file (*.csv)` | `./sheets/Landfire F13 landuse type.csv` | Surface catalog created in Step 4 |
| `fire_layer` | `Fire layer` | `Fire` | Simple fire polygon created in Step 3 |
| `tex_pixel_size` | `Texture resolution (m)` | `1` | Optional map-texture pixel size in metres |
| `nmesh` | `Maximum number of FDS meshes` | `4` | Maximum number of horizontal FDS meshes |
| `cell_size` | `FDS mesh cell size (m)` | `10` | FDS mesh-cell size in metres |
| `t_begin` | `FDS TIME T_BEGIN (s)` | `0` | Simulation start time in seconds |
| `t_end` | `FDS TIME T_END (s)` | `3600` | Simulation end time in seconds |
| `wind_filepath` | `Wind file (*.csv)` | `./sheets/wind.csv` | Wind schedule created in Step 5 |
| `text_filepath` | `Free text appended to the FDS case` | leave empty | Optional verbatim FDS text to append |
| `export_obst` | `Export terrain as FDS OBST namelists` | unchecked | Export the recommended GEOM terrain |

With `origin` empty, qgis2fds uses the centroid of the selected extent. That
point becomes X=0, Y=0 in the local FDS coordinates and determines the UTM zone
used for metric processing.

`pixel_size` controls terrain sampling. `cell_size` separately controls the FDS mesh resolution. qgis2fds aligns the terrain grid so every terrain pixel is square and no partial pixels occur at its borders. The transformed extent itself is not rounded; the aligned grid covers it and may extend beyond it.

GEOM is recommended for new cases. qgis2fds writes it with `IS_TERRAIN=T` and `EXTEND_TERRAIN=T`. The alternative OBST export creates explicit terrain cells, including the edge cells needed to cover padded mesh boundaries.

For a field-by-field reference, see [Input parameters](Input-parameters). For implementation details and diagrams, see the [export algorithm](Export_algorithm).

### Run the exporter

Click `Run`. qgis2fds reports diagnostic messages in the Processing log while it works.

![qgis2fds running in the Processing dialog](p/quickstart/QGIS-running-panel.png)

The exporter performs six stages:

1. loads the surface catalog, wind schedule, and optional FDS text;
2. transforms the extent, chooses a local UTM CRS, and builds the aligned metric terrain grid;
3. prepares and samples the DEM and landuse rasters;
4. classifies the fire polygon on the landuse grid;
5. creates the FDS meshes, assumptions report, and optional texture;
6. writes the FDS file and the BINGEOM terrain companion; an OBST export instead writes the terrain directly into the FDS file.

Messages beginning with `[qgis2fds]` report the selected layers, CRSs, grid and mesh sizes, sampled ranges, fire-cell count, output paths, and output sizes. If a run fails, copy the complete Processing log when asking for support.

Terrain texture rendering has a 60-second timeout. If a visible remote map layer is unavailable or too slow, qgis2fds reports a warning, skips the optional texture, and continues writing the FDS case.

### What happens to the remote WCS layers

The selected DEM and landuse layers are remote. The GDAL warp operation cannot use every QGIS remote-layer source directly, so qgis2fds transparently downloads numeric, extent-limited local copies before sampling them.

For each selected remote raster, qgis2fds:

1. reads the WCS coverage's native CRS, grid, extent, and resolution;
2. transforms the required terrain extent into the coverage CRS;
3. aligns the request to native pixels and adds a one-native-pixel buffer;
4. downloads and validates a fresh, single-band numeric GeoTIFF;
5. keeps the GeoTIFF in the existing `golden_gate/layers` directory;
6. adds the downloaded raster to the root of the QGIS `Layers` panel with a unique name;
7. updates the qgis2fds `dem_layer` or `landuse_layer` project parameter to that local layer.

The original remote layers remain in the `Layers` panel, linked and unchanged. The new local layers are initially unchecked, so they do not unexpectedly change the map rendering or texture. If you explicitly select a remote layer in a later run, it is downloaded again with another unique filename and layer name.

The project is marked as modified, but qgis2fds does not save the whole project automatically. Save `golden_gate.qgz` yourself after a successful export if you want the downloaded layer links and updated parameter selections to persist.

### Inspect the generated files

At the end of the process, qgis2fds writes a complete FDS input to `golden_gate/FDS`.

![The generated FDS input file](p/quickstart/QGIS-FDS-file.png)

The principal files are:

```text
golden_gate/FDS/golden_gate.fds
golden_gate/FDS/golden_gate_terrain.bingeom
golden_gate/FDS/golden_gate_tex.png
```

The `.fds` file begins with comments describing the QGIS project, export date, geographic origin, OpenStreetMap location, terrain and mesh sizes, fire representation, and other assumptions. The same information is printed in the Processing feedback.

The case also contains the calculated `NORTH_BEARING`, fixed `LEVEL_SET_MODE=1`, fuel and fire surfaces, wind ramps, and wildfire diagnostic outputs. The BINGEOM file stores the GEOM terrain efficiently. The PNG is created when a valid map texture can be rendered from the visible project layers.

You can inspect and customize the generated input in a text editor or a compatible FDS editor. The following image shows the terrain in the [BFDS interface](https://www.firetools.org/bfds/).

![Golden Gate terrain in BFDS editor](p/quickstart/BFDS-Golden-Gate.png)

## Step 7: Run FDS

Open a terminal in the `golden_gate/FDS` folder. With a typical FDS installation, run:

```sh
fds golden_gate.fds
```

FDS should read the input and complete without error.

![Running the generated case with FDS](p/quickstart/QGIS-running-FDS.png)

After FDS creates `golden_gate.smv`, open it with:

```sh
smokeview golden_gate.smv
```

Smokeview can display the QGIS-rendered terrain texture:

![Golden Gate terrain with the map texture](p/quickstart/QGIS-smokeview-texture.png)

or the landuse and fire boundary-condition colors:

![Golden Gate terrain colored by surface](p/quickstart/QGIS-smokeview-bc.png)

Remember what this example represents: `LEVEL_SET_MODE=1` advances an empirical surface fire under a spatially uniform global wind. It does not solve terrain-modified atmospheric flow and does not couple fire heat release to the atmosphere.

For troubleshooting, see [Recover from errors](Recover-from-errors).

## Step 8: Import the calculated results into QGIS

Return to QGIS after FDS has created `golden_gate.smv` and its result files. In the `Processing Toolbox`, expand `NIST FDS` and double-click `Import FDS results`.

Use:

| Parameter | Value |
| :-- | :-- |
| `FDS case identifier (CHID)` | `golden_gate` |
| `FDS case folder` | `./FDS` |

Click `Run`. qgis2fds reads the geographic origin and north bearing from `golden_gate.fds`, discovers result files through `golden_gate.smv`, and adds every supported dataset as a separate temporal mesh layer.

The standard exported case can produce `SLCF AGL` layers for `LEVEL SET VALUE`, `TEMPERATURE`, the scalar `U-VELOCITY`, `V-VELOCITY`, and `W-VELOCITY` components, and the derived horizontal `UV-VELOCITY` vector. It can also produce wildfire `BNDF` layers for `FIRE ARRIVAL TIME`, `FIRE RESIDENCE TIME`, and `LS SPREAD RATE`. The exact layers depend on the files FDS actually produced.

Use the QGIS Temporal Controller to move through the time frames and the mesh-layer Symbology properties to style each result.

The persistent UGRID files are written to `golden_gate/FDS/golden_gate_qgis_results`. A later import creates a new numbered directory instead of overwriting it. Save `golden_gate.qgz` manually to retain the imported layer links.

See the [import algorithm](Import_algorithm) for the complete file requirements, georeferencing method, output structure, and limitations.

Here are some examples of the imported results.

The following is an animation of the calculated `LEVEL SET VALUE`:

![LEVEL SET VALUE result](p/import/results-level-set-value.gif)

Here is an animation of the calculated `FIRE ARRIVAL TIME`:

![FIRE ARRIVAL TIME result](p/import/results-fire-arrival-time.gif)

After some processing in QGIS, the following image shows fire-arrival contour lines at 180-second intervals:

![FIRE ARRIVAL TIME contours result](p/import/results-fire-arrival-time-contours.png)

## Step 9: Save the world

This is the most important step.

The effects of a [changing climate](https://pulse.climate.copernicus.eu/) and severe wildfires affect people, ecosystems, and communities around the world. qgis2fds is a small open-source contribution intended to help researchers, students, and practitioners build reproducible wildfire simulations and better understand these risks.

> Planet Earth has got a fever, see [Copernicus real time data](https://pulse.climate.copernicus.eu/) for the details.

![The Golden Gate landscape](p/quickstart/Golden-Gate.jpg)

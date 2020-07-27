This wiki page describes how to use other datasources for terrain geometry.

You can download a working `cern_meyrin.gqs` example file created following the steps of this example from [here](https://github.com/firetools/qgis2fds/tree/master/verification/cern_meyrin).

This example does not have a landuse layer, only the terrain geometry is exported.
The boundary conditions can be added to the terrain faces in [BlenderFDS](http://www.blenderfds.org), the free and open source user interface for FDS.

## Overview of the procedure

**Work in progress**

## Step 1: Select and download terrain data from public sources

**Work in progress**

## Step 2: Create a new QGIS project

Click on `Project > New` in the main menu and start a new empty project.

## Step 3: Populate the new QGIS project with data layers

### Add the digital elevation model layer

**Work in progress**

### Add the OpenStreetMap basemap layer

Add the `OpenStreetMap` data source to the `Layers` panel of your project, as already done in the [Quickstart](Quickstart-(US-LANDFIRE).md) example.

## Step 3: Set your project CRS

Set your project CRS, as already done in the [Quickstart](Quickstart-(US-LANDFIRE).md) example. 

## Step 4: Export the terrain to an FDS case

Look at the `Processing Toolbox` panel and double click on the `Export to NIST FDS > Export terrain` tool.
Then fill in the required informations in the qgis2fds main panel:

<img src="images/QGIS2FDS-Export_terrain_parameters.png" width="600">

Find guidance on each parameter in the [Quickstart](Quickstart-(US-LANDFIRE).md) example.

## Step 5: Set boundary conditions to the terrain

**Work in progress**

## Step 6: Run FDS

Running the FDS solver on the unmodified created case, the Smokeview setup is performed.

By opening the case in Smokeview, you can appreciate the result of your hard work. Here are the Golden Gate terrains, with and without the automatically created texture applied.

**Work in progress**

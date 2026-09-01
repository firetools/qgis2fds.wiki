> :information_source: Updated to qgis2fds 2.0.x

This page shows how to use a local elevation dataset from a provider other than LANDFIRE. The example builds a terrain-only FDS case for the [CERN particle physics laboratory](https://home.cern/) in Meyrin, Geneva, Switzerland, using elevation data from the [Geneva geographic information system (SITG)](https://sitg.ge.ch/).

A maintained [CERN Meyrin reference case](https://github.com/firetools/qgis2fds/tree/master/assets/cases/cern_meyrin) is available in the qgis2fds repository. The steps below explain how to create a similar case yourself.

This example has no landuse catalog, fuel layer, or ignition layer. qgis2fds therefore assigns its built-in `INERT` surface to the terrain. It demonstrates terrain acquisition and export, not a complete wildfire simulation.

> The screenshots are retained from the original SITG and QGIS workflow. Current websites and QGIS may use different colors, labels, or dialog layouts; follow the current labels and values in the text when they differ.

## Understand the elevation product

The terms digital elevation model (DEM), digital terrain model (DTM), and digital surface model (DSM) are not always used consistently:

* a DTM normally represents bare ground;
* a DSM normally represents the upper surface, including buildings and vegetation;
* DEM is often used as a general term for either type of elevation raster.

![Difference between a DTM and a DSM](p/use-other-datasources/CERN-DTM_DSM.png)

This example uses a DSM so that roof and canopy elevations affect the exported surface. It does not create separate building solids, resolve building walls, or define vegetation fuels. Use a DTM when the intended FDS terrain should follow bare ground.

## Step 1: Download numeric elevation data

Open the [SITG catalog](https://sitg.ge.ch/) and search for a numeric surface model covering Meyrin. The original example used the [2017 MNS at 0.5 m resolution](https://sitg.ge.ch/donnees/mna-surface-2017-02); a newer MNS can also be used if its license and metadata suit the case.

Use the catalog's download or extraction tools to request only the required area around CERN. Choose a numeric raster format supported by QGIS, preferably GeoTIFF. ASCII Grid is also suitable.

The following screenshots show the original extraction sequence: select the raster product, draw the requested perimeter, submit the extraction, wait for completion, and download the resulting archive.

![Selecting the SITG DSM product](p/use-other-datasources/CERN-SITG-dialog.png)

![Selecting the DSM download extent](p/use-other-datasources/CERN-DSM-extent.png)

![Downloading the completed DSM extraction](p/use-other-datasources/CERN-download-DSM.png)

Extract the downloaded archive to a writable case directory. Identify the numeric elevation file, such as a `.tif` GeoTIFF or `.asc` ASCII Grid, and retain the supplied metadata.

Do not use a hillshade, aerial image, rendered map, or screenshot as the DEM. qgis2fds needs the numeric elevation values.

## Step 2: Create and save the QGIS project

Start an empty QGIS project and save it as `cern_meyrin.qgz` in the case directory. Saving the project allows qgis2fds to resolve relative paths such as `./FDS`.

## Step 3: Add and check the DEM

Drag the downloaded elevation raster into the QGIS `Layers` panel. QGIS should display a grayscale raster.

![The DSM loaded as a grayscale QGIS raster](p/use-other-datasources/CERN-QGIS-greyscale-map.png)

Open `Layer Properties > Information` and verify:

* the layer is a numeric raster with at least one band;
* band 1 contains elevations in metres;
* the pixel size agrees with the product metadata;
* the extent covers the area to export;
* the CRS is valid.

SITG normally uses `CH1903+ / LV95 (EPSG:2056)` for these data, as described on its [reference-system page](https://sitg.ge.ch/ressources/systeme-reference). If the downloaded file has no CRS, assign `EPSG:2056` only after confirming that value in the product metadata. Assigning a CRS labels existing coordinates; it does not reproject them.

Use the CRS selector in `Layer Properties > Source` if the CRS is genuinely missing.

![Assigning the verified CRS to the elevation layer](p/use-other-datasources/CERN-set-CRS.png)

For easier inspection, set `Layer Properties > Symbology > Render type` to `Hillshade`. This changes only the map appearance; qgis2fds still samples the numeric elevation values from band 1.

You may add OpenStreetMap or another licensed basemap for orientation. Set the project CRS to `CH1903+ / LV95 (EPSG:2056)` if you want project coordinates to match the source data.

![The CERN DSM and reference map in QGIS](p/use-other-datasources/CERN-map-beautified.png)

## Step 4: Create the terrain extent layer

Create a polygon GeoPackage layer named `Extent` in the case directory, with a valid CRS. Draw a simple polygon around the CERN area to export and save the edits.

qgis2fds uses the complete bounding box of this layer as the requested terrain extent. The polygon shape itself is not exported. See [Domain extent layer](Input-parameters#domain-extent-layer--extent_layer) for the exact behavior.

## Step 5: Export the FDS terrain

Open `Processing > Toolbox`, expand `NIST FDS`, and double-click `Export FDS case`. A practical starting configuration is:

| Parameter | Example value |
| :-- | :-- |
| `FDS case identifier (CHID)` | `cern_meyrin` |
| `FDS case folder` | `./FDS` |
| `Domain extent layer` | `Extent` |
| `Terrain resolution (m)` | `1.0` |
| `DEM layer` | the downloaded DSM |
| `Landuse layer` | empty |
| `Fire layer` | empty |
| `Texture resolution (m)` | `1.0` |
| `Maximum number of FDS meshes` | `4` |
| `FDS mesh cell size (m)` | `0.5` |
| `FDS TIME T_BEGIN (s)` | `0` |
| `FDS TIME T_END (s)` | `1` |
| `Export terrain as FDS OBST namelists` | unchecked |

The unchecked OBST option generates the preferred GEOM terrain and its `cern_meyrin_terrain.bingeom` companion file.

The source raster may be much finer than the selected `Terrain resolution (m)`. qgis2fds samples it onto the requested square terrain grid, so you do not need to export every source pixel. Start with a coarser value, inspect the reported grid dimensions and output, and reduce it only when the additional detail is justified. Computational cost is controlled separately by `FDS mesh cell size (m)`.

Review the Processing log before continuing. It reports the selected CRS, aligned grid, sampled elevation range, FDS mesh layout, assumptions, and generated files. See [Input parameters](Input-parameters) for every option.

## Step 6: Run and inspect the case

Run FDS from the generated `FDS` directory:

```bash
fds cern_meyrin.fds
```

A successful one-second run confirms that FDS can initialize the generated terrain and mesh. Open the case in Smokeview to inspect the geometry.

![The exported CERN terrain in Smokeview](p/use-other-datasources/CERN-smokeview.png)

No spreading fire is expected because this terrain-only example does not define fuels or ignition. Add an appropriate landuse raster, surface catalog, and fire layer before treating the result as a wildfire case.

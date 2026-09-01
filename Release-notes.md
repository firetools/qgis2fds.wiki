This wiki page describes the new features of the qgis2fds releases,
that can be installed on all major platforms: Linux, MacOS, and MS Windows.
It also specifies the *required* software version for:
 * the [QGIS application](https://www.blender.org/) hosting the qgis2fds plugin, other versions may not work;
 * the target [FDS](https://pages.nist.gov/fds-smv/) solver, other versions may fail to read the exported cases.

## Now: [qgis2fds dev](https://github.com/firetools/qgis2fds/archive/refs/heads/dev.zip)

This is a placeholder for the **current** development version.
This version is *not recommended* for production use, as it is may be unstable.

| Tool | Required version |
| :--- | ---: |
| QGIS | [4.2](https://www.qgis.org/) |
| FDS  | [6.11.x](https://github.com/firemodels/fds) |

### What's new

* None

***

## 2026-09-01: [qgis2fds 2.0.0](https://github.com/firetools/qgis2fds/releases/tag/v2.0.0)

A new **major** stable release is out, that introduces a complete round-trip workflow between QGIS and FDS: build georeferenced wildfire cases in QGIS, run them with FDS, and import the calculated results back into QGIS.that introduces a complete round-trip workflow between QGIS and FDS: build georeferenced wildfire cases in QGIS, run them with FDS, and import the calculated results back into QGIS.

| Tool | Required version |
| :--- | ---: |
| QGIS | [4.2](https://www.qgis.org/) |
| FDS  | [6.11.x](https://github.com/firemodels/fds) |

### What's new

- Added `Import FDS results`, a new processing algorithm that:
  - imports every calculated `SLCF` result declared with `AGL`;
  - imports `FIRE ARRIVAL TIME`, `FIRE RESIDENCE TIME`, and `LS SPREAD RATE` boundary results;
  - supports structured `BNDF` and `GEOM` boundary output;
  - creates persistent, georeferenced UGRID NetCDF files;
  - adds each quantity as a separate temporal QGIS mesh layer;
  - preserves scalar velocity components and creates a UV-VELOCITY vector layer.
- Completely rewritten `Export FDS case` processing algorithm that:
  - creates an aligned metric terrain grid in the appropriate local UTM CRS;
  - calculates the geographic origin and true-north bearing;
  - exports compact binary `GEOM` terrain by default;
  - retains explicit `OBST` terrain as an alternative;
  - generates balanced, equal-sized FDS meshes;
  - supports DEM-only, landuse, ignition-polygon, wind-schedule, and additional-text workflows;
  - writes wildfire diagnostic slices, boundary quantities, and wind devices.
- Added automatic handling of remote DEM and landuse rasters. qgis2fds downloads and validates an extent-limited native-resolution GeoTIFF, adds it to the project, and uses the local copy for export.
- Improved texture generation. The exporter renders the visible QGIS layer stack and continues without a texture if rendering fails, exceeds safety limits, or takes longer than 60 seconds.
- Improved validation and diagnostics throughout export and import, including staged progress messages, CRS and mesh information, generated-file sizes, assumptions recorded in the FDS input, and clearer failure context.
- Added comprehensive unit, quantitative, and integration tests covering terrain sampling, `GEOM` and `OBST` output, FDS result parsing, georeferencing, plugin packaging, and reference cases.

***

## 2023-06-08: [qgis2fds 1.0.2](https://github.com/firetools/qgis2fds/releases/tag/v1.0.2)

A new **fixing** stable release is out.

| Tool | Required version |
| :--- | ---: |
| QGIS | [3.28](https://www.qgis.org/) |
| FDS  | [6.8.0](https://pages.nist.gov/fds-smv/) |

### What's new

This release only fixes the [issue #48](https://github.com/firetools/qgis2fds/issues/42).

***

## 2023-02-25: [qgis2fds 1.0.1](https://github.com/firetools/qgis2fds/releases/tag/v1.0.1)

A new **fixing** stable release is out.

| Tool | Required version |
| :--- | ---: |
| QGIS | [3.24](https://www.qgis.org/) |
| FDS  | [6.7.9](https://pages.nist.gov/fds-smv/) |

### What's new

This release only fixes the [issue #42](https://github.com/firetools/qgis2fds/issues/42).

***

## 2022-07-21: [qgis2fds 1.0](https://github.com/firetools/qgis2fds/releases/tag/v1.0)

A new **major** stable release is out.

| Tool | Required version |
| :--- | ---: |
| QGIS | [3.24](https://www.qgis.org/) |
| FDS  | [6.7.9](https://pages.nist.gov/fds-smv/) |

### What's new

This release adds many improvements and features:

 * Add DEM layer interpolation.
 * Fix bugs related to command line usage (see wiki).
 * Reduce decimal positions to reduce file size.
 * FDS OBST terrains are now the default, because GEOMs are not considered ready yet by FDS developers.

The code is not yet as clean as I would like, contributors are very much welcome!

***

## 2021-12-29: [qgis2fds 0.90](https://github.com/firetools/qgis2fds/releases/tag/v0.90)

This release adds new features:

 * Added the ability to export an FDS `OBST`s terrain.
 * Improved maintainability of the Python code by moving to full OO approach.
 * Added a new [automatic verification suite](https://github.com/firetools/qgisfds.verification).

***

## 2021-09-10: [qgis2fds 0.80](https://github.com/firetools/qgis2fds/releases/tag/v0.80)

This release adds many new useful features:

 * The user can set multiple fire origins, burning lines, and burned areas with the new `Fire layer` feature. The old `Fire origin` is removed in favor of the new approach.
 * The translation of the landuse attribute from the `Landuse layer` to the FDS boundary condition is now configured with the new `Landuse type *.csv file`. This allows per project configuration of boundary conditions.
 * The user can request the generation of multiple `FDS MESH` namelist for parallel calculation.
 * The `FDS MESH` cell size can be set from the user interface.
 * The `FDS WIND` speed and direction ramps can be directly imported from a *.csv file.
 * A new CIMA Propagator QGIS style (*.qml file) has been added.
 * Relative paths can now be used in the plugin input parameters (eg. `./fds` as exporting path).
 * Improved readability of the Python code.
 * Improved algorithm feedback to the user.

And many bugs are fixed in boundary condition treatment and bingeom generation, due to stricter checks performed by FDS.

See the updated [Quickstart page](Quickstart) for the details.

***

## 2021-06-30: [qgis2fds 0.61](https://github.com/firetools/qgis2fds/releases/tag/v0.61)

 * Fixed macOS bug
 * Slightly improved the algorithm speed

***

## 2021-03-31: [qgis2fds 0.57](https://github.com/firetools/qgis2fds/releases/tag/v0.57)

 * Improved precision of dem sampling
 * Better placement of FDS terrain extent (GEOM) over FDS domain (MESH)
 * Added hidden debug mode for extents

***

## 2021-03-25: [qgis2fds 0.56](https://github.com/firetools/qgis2fds/releases/tag/v0.56)

 * Improved user feedback, now the process progress is clearly displayed

***

## 2021-03-24: [qgis2fds 0.55](https://github.com/firetools/qgis2fds/releases/tag/v0.55)

 * Circumvented a qgis bug when transforming user input to WGS84

***

## 2020-09-30: [qgis2fds 0.54](https://github.com/firetools/qgis2fds/releases/tag/v0.54)

 * Improved IJK generation
 * Corrected WIND to easily show a result 
 * Corrected a little bug from shortlived 0.52 and 0.53 releases.

***

## 2020-09-30: qgis2fds 0.52

 * Updated FDS output, according to current state of levelset development. `FDS GEOM BINARY_NAME` and `READ_BINARY=T` parameters were removed from FDS in favor of `BINARY_FILE`.
 * Added `RGB` to `SURF` to temporary facilitate importing to BFDS.

***

## 2020-07-29: qgis2fds 0.50

 * Updated FDS output, according to current state of levelset development.
 * Moved geometric routines to numpy for speed and efficiency.
 * Improved sanity checks for user input data, better safe than sorry.
 

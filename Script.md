> :information_source: Updated to qgis2fds 2.0.x

This page explains how to call qgis2fds from an external script or terminal without opening QGIS Desktop.

## Use the QGIS Processing Executor

QGIS provides the `qgis_process` command for running Processing algorithms from the command line. The qgis2fds algorithm identifiers are:

```text
NIST FDS:Export FDS case
NIST FDS:Import FDS results
```

The identifiers are case-sensitive and contain spaces, so quote them in shell commands.

Before running either algorithm:

1. install and enable qgis2fds in the QGIS profile used by `qgis_process`;
2. save the QGIS project to disk;
3. make sure the project can open all required layers and relative files.

Check the available Processing plugins and inspect the current qgis2fds arguments with:

```bash
qgis_process plugins list
qgis_process help "NIST FDS:Export FDS case"
qgis_process help "NIST FDS:Import FDS results"
```

An asterisk beside `qgis2fds` in the plugin list means that its Processing provider is loaded. If necessary, enable it with:

```bash
qgis_process plugins enable qgis2fds
```

For QGIS installed as a Flatpak, prefix each command as follows:

```bash
flatpak run --command=qgis_process org.qgis.qgis plugins list
flatpak run --command=qgis_process org.qgis.qgis help "NIST FDS:Export FDS case"
flatpak run --command=qgis_process org.qgis.qgis help "NIST FDS:Import FDS results"
```

## Generate a command from QGIS

The safest way to create a command is to configure the required qgis2fds algorithm in the QGIS Processing dialog and choose `Advanced > Copy as qgis_process Command`. QGIS then supplies the project context, layer references, units, ellipsoid, and quoting required by the selected values.

Save the project first if the command will rely on relative paths. Pass the
case inputs explicitly on the command line, as described below.

## Complete command example

The following Linux example assumes that the project is in a `golden_gate`
directory, with geographic data in `layers/`, support tables in `sheets/`, and
generated files in `FDS/`. Replace the file names and values with those of your
case:

```bash
cd /path/to/golden_gate

qgis_process run "NIST FDS:Export FDS case" \
    --project_path=golden_gate.qgz \
    --distance_units=meters \
    --area_units=m2 \
    --ellipsoid=EPSG:7019 \
    --chid=golden_gate_script \
    --fds_path=./FDS \
    "--extent_layer=layers/Extent.gpkg|layername=Extent" \
    --pixel_size=10 \
    --dem_layer=layers/elevation.tif \
    --landuse_layer=layers/landuse.tif \
    "--landuse_type_filepath=./sheets/Landfire F13 landuse type.csv" \
    "--fire_layer=layers/Fire.gpkg|layername=Fire" \
    --tex_pixel_size=1 \
    --nmesh=4 \
    --cell_size=10 \
    --t_begin=0 \
    --t_end=30 \
    --wind_filepath=./sheets/wind.csv \
    --export_obst=0
```

This writes the preferred GEOM terrain case to `golden_gate/FDS`. Set `export_obst=1` to write OBST terrain instead. The optional `origin` and `text_filepath` inputs are omitted in this example.

With the QGIS Flatpak, replace the `qgis_process` executable at the start of the command with:

```bash
flatpak run --command=qgis_process org.qgis.qgis
```

For example, the command then begins:

```bash
flatpak run --command=qgis_process org.qgis.qgis \
    run "NIST FDS:Export FDS case" \
    --project_path=golden_gate.qgz \
    --chid=golden_gate_script
```

Continue it with the remaining arguments from the complete example.

## Import FDS results

After FDS has created `<chid>.smv` and its referenced result files, the supported results can be persisted as UGRID mesh files with:

```bash
cd /path/to/golden_gate

qgis_process run "NIST FDS:Import FDS results" \
    --project_path=golden_gate.qgz \
    --chid=golden_gate \
    --fds_path=./FDS
```

The importer requires a QGIS project context. Save the project before using a relative `fds_path`. The command reads every supported dataset and complete time frame; there are no quantity or time filter arguments.

The `mesh_layers` result contains the in-memory layer IDs and `output_directory` identifies the new persistent `<chid>_qgis_results` directory. A standalone `qgis_process` invocation exits after processing and does not save layer links into the `.qgz` project. The generated UGRID NetCDF files remain on disk and can be opened in QGIS later. Run the importer in QGIS Desktop and save the project manually when you want the layer links added and retained in one operation.

For the required files and supported datasets, see the [import algorithm](Import_algorithm).

## Pass export case values explicitly

The QGIS Processing dialog uses qgis2fds values stored in the open project as
GUI defaults. Do not rely on those stored values to fill omitted
`qgis_process` arguments: QGIS validates mandatory command-line parameters
before the algorithm can read the project properties.

For a reproducible script, pass every case-specific input explicitly,
especially `extent_layer` and `dem_layer`. Parameters with static defaults may
be omitted only when that default is intentionally wanted. If either a
landuse layer or a fire layer is selected, also pass
`landuse_type_filepath`; a fire layer requires a catalog containing at least
two surface rows.

## Parameter and path rules

The current keys, types, defaults, and validation rules are listed in [Input parameters](Input-parameters). In particular:

* use `extent_layer` for the vector layer whose bounding box defines the terrain;
* quote an entire shell argument when it contains spaces or a pipe character, as shown for GeoPackage layers above;
* omit an optional parameter when it is unused;
* supply `landuse_type_filepath` with either `landuse_layer` or `fire_layer`;
* use `0` or `1` for `export_obst`;
* use a CRS-qualified point for a non-default origin, for example `--origin="-2279359.733937,1963331.421795 [EPSG:5070]"`;
* relative qgis2fds file and folder paths are resolved from the saved project directory.

The `distance_units`, `area_units`, `ellipsoid`, and `project_path` arguments configure the QGIS Processing context. They are not qgis2fds parameters.

## Results and errors

During execution, qgis2fds writes its diagnostic messages to the terminal. On a successful export, `qgis_process` reports the `fds_file` output path. On a successful import, it reports `mesh_layers` and `output_directory`. A non-zero exit status indicates failure and should stop the calling script.

`qgis_process` exports the FDS input files but does not run FDS. Run the generated `<chid>.fds` separately if simulation is part of the automation.

If a selected DEM or landuse layer is remote, qgis2fds creates a fresh local copy in the saved project's `layers/` directory. It does not save the modified QGIS project automatically. See [Input parameters](Input-parameters#remote-raster-inputs) for the complete behavior.

On a headless system without a window manager, set `QT_QPA_PLATFORM=offscreen` before starting the native `qgis_process`, as described in the [QGIS command-line Processing documentation](https://docs.qgis.org/4.2/en/docs/user_manual/processing/standalone.html).

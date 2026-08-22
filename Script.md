> :information_source: Updated to qgis2fds 2.0.x

This page explains how to call qgis2fds from an external script or terminal without opening QGIS Desktop.

## Use the QGIS Processing Executor

QGIS provides the `qgis_process` command for running Processing algorithms from the command line. The qgis2fds algorithm identifier is:

```text
NIST FDS:Export FDS case
```

The identifier is case-sensitive and contains spaces, so quote it in shell commands.

Before running it:

1. install and enable qgis2fds in the QGIS profile used by `qgis_process`;
2. save the QGIS project to disk;
3. make sure the project can open all required layers and relative files.

Check the available Processing plugins and inspect the current qgis2fds arguments with:

```bash
qgis_process plugins list
qgis_process help "NIST FDS:Export FDS case"
```

An asterisk beside `qgis2fds` in the plugin list means that its Processing provider is loaded. If necessary, enable it with:

```bash
qgis_process plugins enable qgis2fds
```

For QGIS installed as a Flatpak, prefix each command as follows:

```bash
flatpak run --command=qgis_process org.qgis.qgis plugins list
flatpak run --command=qgis_process org.qgis.qgis help "NIST FDS:Export FDS case"
```

## Generate a command from QGIS

The safest way to create a command is to configure `Export FDS case` in the QGIS Processing dialog and choose `Advanced > Copy as qgis_process Command`. QGIS then supplies the project context, layer references, units, ellipsoid, and quoting required by the selected values.

Save the project first if the command will rely on relative paths or stored qgis2fds parameter values.

## Complete command example

The following Linux example assumes that the project and its input files are in one `golden_gate` directory. Replace the file names and values with those of your case:

```bash
cd /path/to/golden_gate

qgis_process run "NIST FDS:Export FDS case" \
    --project_path=golden_gate.qgz \
    --distance_units=meters \
    --area_units=m2 \
    --ellipsoid=EPSG:7019 \
    --chid=golden_gate_script \
    --fds_path=./FDS \
    "--extent_layer=Extent.gpkg|layername=Extent" \
    --pixel_size=10 \
    --dem_layer=elevation.tif \
    --landuse_layer=landuse.tif \
    "--landuse_type_filepath=Landfire F13 landuse type.csv" \
    "--fire_layer=Fire.gpkg|layername=Fire" \
    --tex_pixel_size=2 \
    --nmesh=4 \
    --cell_size=10 \
    --t_begin=0 \
    --t_end=30 \
    --wind_filepath=wind.csv \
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

## Use values stored in the project

qgis2fds stores its parameter selections in the QGIS project. If a saved project already contains a complete valid configuration, a script can load those values and override only what changes:

```bash
qgis_process run "NIST FDS:Export FDS case" \
    --project_path=/path/to/golden_gate/golden_gate.qgz \
    --chid=golden_gate_short_run \
    --fds_path=./FDS \
    --t_begin=0 \
    --t_end=30
```

Command-line values take precedence over stored values. The project must have been saved after configuring qgis2fds for the stored selections to be available to another process.

## Parameter and path rules

The current keys, types, defaults, and validation rules are listed in [Input parameters](Input-parameters). In particular:

* use `extent_layer` for the vector layer whose bounding box defines the terrain;
* quote an entire shell argument when it contains spaces or a pipe character, as shown for GeoPackage layers above;
* omit an optional parameter when it is unused;
* use `0` or `1` for `export_obst`;
* use a CRS-qualified point for a non-default origin, for example `--origin="-2279359.733937,1963331.421795 [EPSG:5070]"`;
* relative qgis2fds file and folder paths are resolved from the saved project directory.

The `distance_units`, `area_units`, `ellipsoid`, and `project_path` arguments configure the QGIS Processing context. They are not qgis2fds parameters.

## Results and errors

During execution, qgis2fds writes its diagnostic messages to the terminal. On success, `qgis_process` reports the `fds_file` output path. A non-zero exit status indicates failure and should stop the calling script.

`qgis_process` exports the FDS input files but does not run FDS. Run the generated `<chid>.fds` separately if simulation is part of the automation.

If a selected DEM or land-use layer is remote, qgis2fds creates a fresh local copy in the saved project's `layers/` directory. It does not save the modified QGIS project automatically. See [Input parameters](Input-parameters#remote-raster-inputs) for the complete behavior.

On a headless system without a window manager, set `QT_QPA_PLATFORM=offscreen` before starting the native `qgis_process`, as described in the [QGIS command-line Processing documentation](https://docs.qgis.org/4.2/en/docs/user_manual/processing/standalone.html).

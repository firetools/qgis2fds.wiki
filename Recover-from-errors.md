> :information_source: Updated to qgis2fds 2.0.x

This page explains the errors and warnings produced by `NIST FDS > Export FDS case` and `NIST FDS > Import FDS results`.

## Export: start with the Processing log

qgis2fds reports progress and diagnostic information in the Processing feedback. Search for the last message beginning with:

```text
[qgis2fds] Export failed while ...
```

It identifies the active export stage, exception type, and original error message. The six stages are:

1. loading the surface, wind, and optional text files;
2. preparing the metric terrain grid;
3. sampling the DEM and landuse rasters;
4. applying fire polygons;
5. building meshes, assumptions, and the texture;
6. writing the FDS and terrain files.

Correct the first reported error and run the exporter again. Later messages may only be consequences of that first problem.

You can cancel an export from the Processing dialog. Cancellation may not be immediate while QGIS is waiting for a remote server or completing a raster operation.

## Missing or invalid parameters

### `<parameter label> is required`

Select a value for the named required parameter. The required inputs are `chid`, `fds_path`, `extent_layer`, `pixel_size`, `dem_layer`, `tex_pixel_size`, `nmesh`, `t_begin`, `t_end`, and `export_obst`.

### `CHID may contain only ...`

Use only letters, digits, underscores, periods, and hyphens in `chid`. Do not use spaces or directory separators.

### `t_end must be greater than or equal to t_begin`

Increase `t_end` or reduce `t_begin` so the FDS time interval is valid.

### `landuse_type_filepath is required when landuse_layer is set`

Select a surface-catalog CSV whenever a landuse raster is selected. Alternatively, clear both landuse inputs to create a DEM-only `INERT` terrain case.

### `landuse_type_filepath is required when fire_layer is set`

Select a surface-catalog CSV whenever a fire layer is selected. The catalog
provides the default perimeter and interior surfaces used for the fire
polygons.

### `The landuse type file must contain at least two surfaces when a fire layer is selected`

Add at least two surface rows to the catalog. Its penultimate row supplies the
default fire-perimeter surface and its final row supplies the default
fire-interior surface.

See [Input parameters](Input-parameters) for the complete parameter contract.

## Project and file-path errors

### `Relative paths require the QGIS project to be saved to disk`

Save the QGIS project as `.qgz` or `.qgs`, then retry. Relative paths are resolved from the directory containing the project.

### `DEM remote layer requires the QGIS project to be saved ...`

### `Landuse remote layer requires the QGIS project to be saved ...`

Save the project before selecting a remote raster. qgis2fds needs the project directory to create the persistent `layers/` subdirectory.

### `File not found: ...`

Check `landuse_type_filepath`, `wind_filepath`, or `text_filepath`. For a relative path, confirm that the file exists relative to the QGIS project rather than the current shell or QGIS installation directory.

### Failure while preparing or writing the output directory

Check that:

- the parent directory exists or can be created;
- your account can write to `fds_path`;
- the disk has free space;
- another application is not locking the output file.

GEOM output writes `<chid>.fds`, `<chid>_terrain.bingeom`, and optionally `<chid>_tex.png`. OBST output does not write a new BINGEOM file.

## Extent, origin, and CRS errors

### `The domain extent layer has no valid CRS`

Assign the CRS that correctly describes the extent layer's stored coordinates. Do not guess a CRS merely to make the warning disappear.

### `The domain extent layer is empty`

Confirm that `extent_layer` contains geometry and has a non-empty layer extent.

### `DEM layer is not valid` or `Landuse layer is not valid`

Reload the raster and confirm that QGIS can open it. Then select the valid layer in the exporter.

### `DEM layer has no valid CRS`, `Landuse layer has no valid CRS`, or `The fire layer has no valid CRS`

Assign the CRS declared by the data provider. If the layer appears in the wrong location after assigning it, verify that you selected the CRS describing its existing coordinates rather than a desired output CRS.

### `Longitude is outside the valid range`

Check the project CRS and `origin`. A coordinate interpreted in the wrong project CRS can transform to an invalid longitude.

### `The selected domain is outside the supported UTM latitude range`

qgis2fds uses a local UTM working CRS and supports origins from 80° S to 84° N. Domains outside that range cannot currently be exported.

### `Cannot calculate true north at the domain origin`

Confirm that the project CRS and origin are valid and that QGIS can transform the origin to the selected local UTM CRS.

## Remote raster download errors

Remote DEM and landuse layers are downloaded to fresh, extent-limited local GeoTIFFs before sampling. The original remote layer remains unchanged.

### `Cannot read WCS metadata for remote layer ...`

The service may be unavailable, the URL may be incorrect, or the selected layer may not expose a numeric WCS coverage. Verify the connection in QGIS and retry. Prefer the original numeric WCS source when the provider offers one.

### `WCS layer ... does not describe a native rectified grid`

### `WCS layer ... has no valid native CRS`

### `WCS layer ... has no usable native resolution` or `... native extent`

The service metadata is not sufficient to construct the required native-resolution subset. Select another numeric coverage or download a local raster from the data provider.

### `Remote numeric layer ... does not report a native resolution`

The generic remote provider does not expose a usable grid size. Use a numeric WCS coverage or a local raster file instead.

### `Remote layer ... cannot be converted to a raw numeric coverage`

### `Remote layer ... does not use an HTTP service`

The selected rendered layer does not identify one HTTP coverage that qgis2fds can request numerically. Select the original numeric WCS coverage or a file-backed raster instead.

### `The remote raster does not cover the complete requested extent`

The selected coverage does not contain the complete aligned terrain grid. Use a raster that covers it completely or change the selected extent.

qgis2fds does not fill missing DEM coverage with zero elevation.

### `The WCS download for remote layer ... failed`

Check the network connection and confirm that the service is responding in QGIS. Public services can be temporarily unavailable; retry later if necessary.

### `Cannot create the local copy ...` or `QGIS could not save remote layer ...`

Check write permission and free space in the project's `layers/` directory. If those are correct, the remote provider may not support raw raster export; use its numeric WCS coverage or download a local GeoTIFF manually.

### `The downloaded ... layer ... is not a single-band numeric raster`

The server returned rendered colors, multiple bands, an error document, or another unsupported response instead of the numeric coverage. Select the numeric WCS layer or use a valid local GeoTIFF.

### `The local ... raster does not match the requested native WCS grid`

The returned CRS, dimensions, resolution, or extent differs from the requested native grid. This usually indicates inconsistent service metadata or a server-side resampling response. Use another coverage or create a local raster with reliable grid metadata.

An interrupted download leaves no published local layer. qgis2fds removes its temporary `.part.tif` file and performs a fresh download when the remote layer is selected again.

## Raster preparation and DEM errors

### `Cannot prepare raster ...` or `Warped raster ... is not valid`

Confirm that the source raster is valid, numeric, and readable in QGIS. For remote data, confirm that the local-copy step completed and select the new local layer if needed.

### `Raster data type ... is not supported`

Convert the source to a normal numeric GeoTIFF data type supported by QGIS and NumPy, then select the converted layer.

### `Cannot read the prepared raster` or `Raster block contains ... values; expected ...`

The QGIS raster provider did not return the aligned block requested by qgis2fds. Save or convert the raster to a local GeoTIFF and retry. Include the complete log in a bug report if the error persists.

### `DEM has no elevation at terrain cell ...`

The DEM contains a NoData or non-finite value inside the aligned terrain grid. Use a DEM with complete coverage or repair its missing cells before exporting. qgis2fds stops rather than silently replacing missing elevation with zero.

## Surface-catalog and wind errors

### `Cannot read landuse type file ...`

Check that the CSV:

- has a header and at least two columns;
- contains an integer code and an FDS `SURF` namelist on every non-empty row;
- gives every namelist an `ID`;
- has no duplicate landuse code;
- has no duplicate `SURF ID`.

The last two rows remain the default fire-perimeter and fire-interior surfaces.

### `The landuse type file contains no surfaces`

Add at least one valid surface row below the CSV header.

### `Cannot read wind file ...`

Check that the CSV has a header and at least three columns containing finite `Time`, `Speed`, and `Direction` values. Speeds cannot be negative, and times must be strictly increasing. Duplicate times are invalid.

### `The wind file contains no samples`

Add at least one data row, or clear `wind_filepath` to export a constant zero-speed wind.

## Fire-layer errors

### `Cannot transform fire feature ...`

Verify the fire layer CRS and feature geometry. qgis2fds attempts to repair invalid geometries, but a feature still needs coordinates that QGIS can transform to the terrain CRS.

Empty fire geometries are ignored. Missing or non-numeric `bc_in` and `bc_out` values use the final-two-row surface-catalog defaults.

## Warnings that do not stop the export

### `Unknown landuse codes use the fallback surface`

The sampled raster contains values not present in the surface catalog. Add the missing codes to the CSV for an explicit mapping. Until then, qgis2fds uses code `0` when available, or otherwise the first catalog surface.

### `Texture skipped: requested image is ...`

Increase `tex_pixel_size` to reduce the image dimensions. qgis2fds skips textures larger than 16,384 pixels on either axis or 100,000,000 pixels in total.

### `Texture skipped: the project has no visible layers`

Enable at least one valid layer in the Layers panel if a Smokeview terrain texture is wanted.

### `Texture rendering failed; no terrain image was written`

Check the visible layer providers and try rendering the same extent in QGIS. A slow or unavailable remote basemap may prevent rendering.

### `Texture rendering timed out after 60 s`

At least one visible layer did not finish rendering within the texture timeout. A remote WMS, WCS, XYZ, or other network layer may be slow or unavailable. Hide the unavailable layer, replace it with a local copy, or retry when the service is available. The exporter cancels the texture job and continues writing the FDS case without `TERRAIN_IMAGE`.

Texture warnings do not invalidate the FDS export. qgis2fds writes the case without `TERRAIN_IMAGE`.

## FDS reports an error after export

The qgis2fds exporter does not run FDS. A successful export means that the input and terrain files were written; it does not validate custom surfaces, user-supplied FDS text, or the suitability of the case.

If FDS rejects the case:

1. read the first `ERROR` in `<chid>.out` or the terminal output;
2. confirm that `<chid>.fds` and, for GEOM, `<chid>_terrain.bingeom` are together in `fds_path`;
3. test without optional `text_filepath` content;
4. validate customized `SURF` namelists and wind data;
5. include the FDS version and first error when requesting support.

## Import FDS result errors

The importer reports five stages. Search the Processing feedback for the last message beginning with:

```text
[qgis2fds] FDS result import failed while ...
```

The message identifies whether the failure happened while reading parameters, reading case georeferencing, importing AGL slices, importing wildfire boundary results, or finalizing layers.

### `FDS input file not found: ...`

Confirm that `fds_path` points to the directory containing `<chid>.fds` and that `chid` exactly matches the case prefix. Relative paths are resolved from the saved QGIS project directory.

### `Smokeview manifest file not found: ...`

FDS creates `<chid>.smv` when the simulation starts; the exporter does not create it. Run FDS first and keep the manifest in the same directory as `<chid>.fds`.

### `MISC does not define ORIGIN_LAT`, `ORIGIN_LON`, or `NORTH_BEARING`

The importer needs all three active values to place local FDS coordinates on the map. Use the georeferenced `.fds` input generated by qgis2fds, or add correct values to its active `MISC` namelist. Values shown only in comments are intentionally ignored.

### `The selected domain is outside the supported UTM latitude range`

The origin must lie between 80° S and 84° N so qgis2fds can select a local UTM CRS. Also confirm that `ORIGIN_LAT` and `ORIGIN_LON` were not exchanged.

### `The Smokeview manifest contains no mesh grids`

The `.smv` file is empty, truncated, from another case, or lacks the `GRID` and coordinate records required to reconstruct the FDS meshes. Wait for FDS to finish initialization and confirm that Smokeview can open the same manifest.

### A referenced slice, boundary, or geometry-topology file is missing

Keep the `.smv` file and all referenced `.sf`, `.bf`, `.be`, and `.gcf` files together in the original case directory. Do not rename individual result files. Confirm that every FDS mesh process completed and copied its files to the shared case directory.

### `No SLCF AGL or supported wildfire BNDF results were found`

The manifest contains neither an `SLCF` declared with `AGL_SLICE` nor one of these boundary quantities:

- `FIRE ARRIVAL TIME`;
- `FIRE RESIDENCE TIME`;
- `LS SPREAD RATE`.

Add the required output namelists to the FDS input, run FDS again, and import the new results. Ordinary `PBX`, `PBY`, and `PBZ` slices are not imported.

### `Cell-centered BNDC boundary output is not yet supported`

Use vertex-centred `BNDF` output. The importer does not currently read the cell-centred `BNDC` binary layout.

### Topology, mesh-set, or time-frame mismatch

Every per-mesh file contributing to one QGIS layer must describe the same topology and time frames. A mismatch commonly means that files from different FDS runs were mixed, one mesh process stopped early, or an old result remained after changing the mesh layout. Move the old results aside, rerun FDS in a clean case directory, and import that consistent set.

### `Ignored an incomplete final frame in ...`

This is a warning, not an error. FDS had not finished writing the last Fortran record when qgis2fds read it. All earlier complete frames are imported. Wait for FDS to finish and run the importer again when the final frame is needed.

### `QGIS could not persist` or `QGIS could not reload` the generated mesh

Check free disk space and write permission in `fds_path`. Confirm that the QGIS installation includes the MDAL UGRID/NetCDF provider. Do not move a partially written file into the project; run the importer again, which creates a fresh numbered output directory.

### Only `Bed Elevation` is visible

`Bed Elevation` is the static frame group created by the QGIS mesh provider. qgis2fds activates the imported result group automatically. Open `Layer Properties > Symbology` to select the imported scalar or vector group, and enable the Temporal Controller to choose a time frame.

### Files remain after a failed import

qgis2fds waits until all supported datasets have been read and persisted before adding any layers to the project. A late error therefore leaves no partial layer set, but valid NetCDF files already written to that run's unique `<chid>_qgis_results...` directory can remain. They can be inspected or removed manually.

See the [import algorithm](Import_algorithm) for the full data contract and output layout.

## Report an unexpected error

If the remedies above do not resolve the issue, file a report in the [qgis2fds issue tracker](https://github.com/firetools/qgis2fds/issues) and include:

- qgis2fds, QGIS, Python, GDAL, and FDS versions as applicable;
- the complete Processing input-parameter list;
- the complete Processing log, including all `[qgis2fds]` messages;
- the generated FDS assumptions header, if a file was written;
- for importer failures, `<chid>.fds`, the relevant portion of `<chid>.smv`, and the referenced result filenames;
- the first FDS error, when the exporter succeeded but FDS failed;
- a minimal project or reproducible data subset when it can be shared.

Remove passwords, access tokens, and private service URLs before posting logs publicly.

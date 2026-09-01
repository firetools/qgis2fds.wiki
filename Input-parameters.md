> :information_source: Updated to qgis2fds 2.0.x

This page documents every public input of the `NIST FDS` Processing algorithms. `Export FDS case` exposes the complete case-building interface. `Import FDS results` deliberately reuses only `chid` and `fds_path`.

The labels, parameter keys, order, defaults, optional flags, and Advanced flags below are taken directly from [`source/parameters.py`](https://github.com/firetools/qgis2fds/blob/master/source/parameters.py). The keys are part of the compatibility contract with saved QGIS projects, Processing models, and `qgis_process` commands.

For a complete export example, see [Quickstart](Quickstart). For implementation details, see the [export](Export_algorithm) and [import](Import_algorithm) algorithm pages.

## Export parameter reference

QGIS initially collapses parameters marked **Advanced**. Expand the Advanced section of the Processing dialog to see them.

| Exact QGIS label | Processing key | Type | Required | Default | Advanced |
| :-- | :-- | :-- | :--: | :-- | :--: |
| `FDS case identifier (CHID)` | `chid` | String | Yes | `terrain` | No |
| `FDS case folder` | `fds_path` | Folder | Yes | `./FDS` | No |
| `Domain extent layer` | `extent_layer` | Vector layer | Yes | — | No |
| `Terrain resolution (m)` | `pixel_size` | Number | Yes | `10.0` | No |
| `FDS domain origin (defaults to extent centroid)` | `origin` | Point | No | Empty | Yes |
| `DEM layer` | `dem_layer` | Raster layer | Yes | — | No |
| `Landuse layer` | `landuse_layer` | Raster layer | No | Empty | No |
| `Landuse type file (*.csv)` | `landuse_type_filepath` | File | No¹ | Empty | No |
| `Fire layer` | `fire_layer` | Vector layer | No | Empty | No |
| `Texture resolution (m)` | `tex_pixel_size` | Number | Yes | `10.0` | Yes |
| `Maximum number of FDS meshes` | `nmesh` | Integer | Yes | `1` | Yes |
| `FDS mesh cell size (m)` | `cell_size` | Number | No | `10.0` | Yes |
| `FDS TIME T_BEGIN (s)` | `t_begin` | Number | Yes | `0.0` | Yes |
| `FDS TIME T_END (s)` | `t_end` | Number | Yes | `0.0` | Yes |
| `Wind file (*.csv)` | `wind_filepath` | File | No | Empty | No |
| `Free text appended to the FDS case` | `text_filepath` | File | No | Empty | No |
| `Export terrain as FDS OBST namelists` | `export_obst` | Boolean | Yes | `False` | Yes |

¹ `landuse_type_filepath` is optional in the Processing definition, but it is required when `landuse_layer` or `fire_layer` is selected. A fire layer requires at least two catalog rows.

## Import parameter reference

`Import FDS results` has exactly two inputs, with the same labels, keys, types, defaults, validation, relative-path rules, and stored project values used by the exporter:

| Exact QGIS label | Processing key | Type | Required | Default |
| :-- | :-- | :-- | :--: | :-- |
| `FDS case identifier (CHID)` | `chid` | String | Yes | `terrain` |
| `FDS case folder` | `fds_path` | Folder | Yes | `./FDS` |

The importer exposes no quantity, height, mesh, or time filters. It imports every supported dataset and every complete time frame advertised by `<chid>.smv`.

Its Processing outputs are:

| Output key | Exact QGIS description | Value |
| :-- | :-- | :-- |
| `mesh_layers` | `Imported temporal mesh layers` | IDs of the mesh layers added to the current project |
| `output_directory` | `Persistent imported mesh data` | New directory containing the generated UGRID NetCDF files |

## Basic parameters

### `FDS case identifier (CHID)` — `chid`

Sets the FDS case identifier and filename prefix. For example, the exporter generates:

```text
golden_gate.fds
golden_gate_terrain.bingeom
golden_gate_tex.png
```

The BINGEOM file is generated only for GEOM terrain, and the texture is generated only when QGIS renders it successfully.

After surrounding whitespace is removed, `chid` may contain only:

- letters `A–Z` and `a–z`;
- digits `0–9`;
- underscores, periods, and hyphens.

The value is written to the FDS `HEAD` namelist as `CHID`.

The importer uses the same value to locate `golden_gate.fds`, `golden_gate.smv`, and their referenced result files.

### `FDS case folder` — `fds_path`

Sets the directory containing the FDS case. The exporter creates the directory when necessary. The importer requires it to contain the selected case's `.fds`, `.smv`, and referenced result files.

An absolute path is used directly. A relative path such as the default `./FDS` is resolved from the directory containing the saved QGIS project. Saving a project as:

```text
/cases/golden_gate/golden_gate.qgz
```

and using `./FDS` writes the case below:

```text
/cases/golden_gate/FDS
```

### `Domain extent layer` — `extent_layer`

Selects the vector layer whose complete layer extent defines the requested terrain bounds. qgis2fds uses the layer's bounding rectangle, not the individual feature shapes.

The layer must:

- have a valid CRS;
- contain geometry with a non-empty extent.

qgis2fds transforms the bounding rectangle to a local UTM CRS and expands it symmetrically to a whole number of square terrain cells. The source vector layer itself is not modified.

### `Terrain resolution (m)` — `pixel_size`

Sets the side length, in metres, of every square cell in the aligned terrain grid. The minimum accepted value is `0.01` m.

This resolution controls:

- DEM and landuse sampling;
- fire-polygon classification;
- the number of terrain cells;
- GEOM/BINGEOM or OBST terrain detail.

A smaller value produces more terrain cells and larger outputs. It does not set the FDS mesh resolution; that is controlled independently by `cell_size`.

### `DEM layer` — `dem_layer`

Selects the required digital elevation model. The layer must be valid and have a valid CRS. qgis2fds samples raster band 1 with bilinear interpolation because elevation is continuous.

Every aligned terrain cell must have a finite DEM value. Missing DEM samples stop the export and identify the affected grid cell.

When the layer is remote, qgis2fds first creates and validates an extent-limited local numeric copy. See [Remote raster inputs](#remote-raster-inputs).

### `Landuse layer` — `landuse_layer`

Selects the optional categorical raster used to assign FDS surfaces to terrain cells. qgis2fds samples band 1 with nearest-neighbour interpolation so class identifiers are not blended.

Finite samples are rounded to the nearest integer. Missing or non-finite
samples become code `0`. If no landuse layer is selected, every terrain cell
starts with code `0`. A DEM-only case uses the built-in code `0` → `INERT`
surface; when a catalog is supplied, its normal code-resolution rules apply.

Selecting this parameter makes `landuse_type_filepath` mandatory.

### `Landuse type file (*.csv)` — `landuse_type_filepath`

Selects the surface catalog that maps integer landuse codes to complete FDS `SURF` namelists. Relative paths are resolved from the saved QGIS project directory.

The UTF-8 CSV must have a header and at least two columns. Each non-empty data row contains:

1. an integer landuse code;
2. an FDS `SURF` namelist containing an `ID`.

For example:

```csv
landuse,SURF
0,"&SURF ID='NA' RGB=255,255,255 /"
1,"&SURF ID='A01' RGB=255,254,212 VEG_LSET_FUEL_INDEX=1 /"
1000,"&SURF ID='Ignition' VEG_LSET_IGNITE_TIME=0. COLOR='RED' /"
1001,"&SURF ID='Burned' RGB=20,20,20 /"
```

Landuse codes and `SURF ID` values must be unique. Unknown sampled codes use code `0` when it exists, or otherwise the first catalog row, and produce a Processing warning.

The final-two-row fire convention is part of the current format:

- the penultimate row is the default fire-perimeter surface;
- the final row is the default fire-interior surface.

When a fire layer is selected, this file is required and must contain at least
two surface rows so the perimeter and interior defaults are both defined.

### `Fire layer` — `fire_layer`

Selects an optional vector layer containing fire polygons. No custom fields
are required, but `landuse_type_filepath` must select a catalog containing at
least two surface rows.

For every usable feature, qgis2fds:

1. transforms its geometry to the terrain CRS;
2. buffers it outward by one `pixel_size`;
3. classifies cell centres in the buffer with the perimeter code;
4. classifies cell centres in the original polygon with the interior code.

The final two surface-catalog rows provide the default codes. Optional numeric fields can override them per feature:

- `bc_out` overrides the perimeter code;
- `bc_in` overrides the interior code.

All perimeters are applied before all interiors, so original fire polygons take precedence where features overlap.

### `Wind file (*.csv)` — `wind_filepath`

Selects an optional CSV containing the global wind schedule. Relative paths are resolved from the saved QGIS project directory.

The file must have a header and at least these three columns:

```csv
Time,Speed,Direction
0,2,45
180,5,90
360,10,135
```

- `Time` is in seconds;
- `Speed` is in metres per second and cannot be negative;
- `Direction` is in degrees.

All values must be finite. Times must be strictly increasing; duplicate or decreasing times are rejected because FDS ramp coordinates must be unique.

qgis2fds writes separate FDS ramps for speed and direction. Without a wind file, it writes a constant zero-speed wind. In the fixed `LEVEL_SET_MODE=1`, wind is spatially uniform and is not modified by terrain.

### `Free text appended to the FDS case` — `text_filepath`

Selects an optional UTF-8 text or FDS file. Its content is inserted near the end of the generated input, immediately before `TAIL`, under a `User-supplied FDS text` comment.

Surrounding whitespace is removed; the enclosed content is otherwise retained. The user is responsible for valid FDS syntax and for avoiding conflicts with generated namelists.

## Advanced parameters

### `FDS domain origin (defaults to extent centroid)` — `origin`

Sets the point represented by X=0, Y=0 in the local FDS horizontal coordinate system. It is not a fire origin.

When supplied, QGIS interprets the point in the project CRS. A CRS-qualified Processing value can also preserve another input CRS, for example:

```text
-2279359.733937,1963331.421795 [EPSG:5070]
```

When empty, qgis2fds uses the centre of the terrain extent. The origin determines:

- the local UTM zone used for metric processing;
- the offset of horizontal FDS coordinates;
- `ORIGIN_LAT` and `ORIGIN_LON` in `MISC`;
- the location where `NORTH_BEARING` is calculated.

### `Texture resolution (m)` — `tex_pixel_size`

Sets the map units per pixel of the Smokeview terrain texture. The default is `10.0` m and the minimum is `0.01` m. A smaller value creates a larger image.

There is no separate texture-layer parameter in qgis2fds 2.0.x. The texture renderer uses all currently visible, valid QGIS project layers in their layer order.

Texture generation is skipped with a warning if:

- no valid project layer is visible;
- either output dimension would exceed 16,384 pixels;
- the image would exceed 100,000,000 pixels;
- rendering takes longer than 60 seconds, for example because a visible remote layer is unavailable;
- QGIS cannot render or save the PNG.

Texture failure does not stop case generation. The FDS file simply omits `TERRAIN_IMAGE`.

### `Maximum number of FDS meshes` — `nmesh`

Sets the maximum number of horizontal FDS meshes. The minimum and default are both `1`.

This is an upper limit, not an exact requested count. qgis2fds examines X/Y layouts whose product does not exceed `nmesh`, favoring balanced mesh proportions and greater use of the permitted count. Every selected mesh has identical dimensions and is replicated with an FDS `MULT` namelist.

### `FDS mesh cell size (m)` — `cell_size`

Sets the X, Y, and Z size of the cubic FDS mesh cells. The default is `10.0` m and the minimum value exposed by QGIS is `0.01` m.

qgis2fds rounds the horizontal `IJK` values upward so the mesh array contains the full terrain grid and a positive symmetric margin. It calculates the vertical `IJK` from the DEM elevation range and vertical clearance rules described in the [export algorithm](Export_algorithm#vertical-mesh-layout).

`cell_size` controls the fluid-domain discretization and computational cost. It is independent of the terrain `pixel_size`. The terrain-to-mesh resolution ratio is included in the assumptions.

### `FDS TIME T_BEGIN (s)` — `t_begin`

Sets `T_BEGIN` in the generated FDS `TIME` namelist, in seconds. The default is `0.0`.

### `FDS TIME T_END (s)` — `t_end`

Sets `T_END` in the generated FDS `TIME` namelist, in seconds. The default is `0.0`, and the value must be greater than or equal to `t_begin`.

### `Export terrain as FDS OBST namelists` — `export_obst`

Selects the terrain representation:

- `False` (default): write the preferred GEOM terrain to `<chid>_terrain.bingeom` and use `IS_TERRAIN=T, EXTEND_TERRAIN=T`;
- `True`: write explicit FDS `OBST` namelists into `<chid>.fds`, including edge strips and corner cells that cover padded mesh boundaries.

An OBST export does not create a new BINGEOM file. A file left by an earlier GEOM export may remain in the output folder, but the new OBST case does not reference it.

## Remote raster inputs

When `dem_layer` or `landuse_layer` is remote, qgis2fds automatically:

1. determines its native numeric grid, CRS, coverage, and resolution;
2. requests the required extent with a one-native-pixel buffer;
3. validates the downloaded single-band numeric GeoTIFF;
4. keeps it under the saved project's `layers/` directory with a unique filename;
5. adds a uniquely named, initially unchecked local layer at the root of the Layers panel;
6. changes the corresponding stored qgis2fds parameter to that new layer.

The original remote layer is left linked and unchanged. Selecting a remote layer again always creates a fresh download. qgis2fds does not cache, reuse, migrate, group, or deduplicate existing copies.

The project is marked as modified but is not saved automatically. Save it manually if you want the new local-layer links and parameter selections to persist.

## Stored project values

After reading the inputs, qgis2fds stores them under the `qgis2fds` group in the current QGIS project. The shared `chid` and `fds_path` values therefore pass directly from export to import and become defaults the next time either Processing algorithm opens in QGIS Desktop.

- Raster and vector selections are stored as QGIS layer IDs.
- Relative file and folder paths are preserved when possible.
- A text-form point retains its CRS-qualified representation.
- Numeric and Boolean values are stored with their original types.

These project keys use the Processing names in the reference table, not the human-readable labels. qgis2fds marks the project as modified but never saves the whole project automatically.

The stored values are GUI defaults. A `qgis_process` command should pass its
case-specific parameters explicitly because QGIS validates mandatory inputs
before the algorithm can read stored project properties.

## Validation summary

Before and during export, qgis2fds checks that:

- required parameters are present;
- `chid` contains only supported characters;
- `t_end` is greater than or equal to `t_begin`;
- a landuse catalog is supplied with a landuse raster or fire layer;
- a catalog used with a fire layer contains at least two surface rows;
- relative paths can be resolved from a saved project;
- selected layers and their CRSs are valid;
- remote rasters cover the complete required extent and match the requested native grid;
- DEM samples are finite;
- surface-catalog and wind files follow their required formats.

Failures identify the active export stage in the Processing feedback. See [Recover from errors](Recover-from-errors) for troubleshooting guidance.

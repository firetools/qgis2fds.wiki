> :information_source: Updated to qgis2fds 2.0.x

This page answers common questions about qgis2fds 2.0.x. See [Quickstart](Quickstart) for a complete first case, [Input parameters](Input-parameters) for the Processing inputs, and the [export](Export_algorithm) and [import](Import_algorithm) algorithm pages for implementation details.

## What does qgis2fds export?

The `NIST FDS > Export FDS case` Processing algorithm combines:

- a required terrain extent and digital elevation model (DEM);
- an optional landuse raster and its FDS surface catalog;
- optional fire polygons;
- an optional time-dependent wind schedule;
- an optional file containing additional FDS text.

It writes a complete FDS input file, terrain geometry, and—when QGIS can render it—a Smokeview terrain texture. The exporter also adds wildfire diagnostic outputs to the FDS input.

qgis2fds generates the case files only. It does not start FDS or Smokeview.

## What FDS results can qgis2fds import?

`NIST FDS > Import FDS results` imports:

- every calculated `SLCF` quantity declared with `AGL_SLICE`, at every available AGL height;
- `FIRE ARRIVAL TIME`, `FIRE RESIDENCE TIME`, and `LS SPREAD RATE` boundary output.

Each quantity becomes a separate temporal QGIS mesh layer. `U-VELOCITY`, `V-VELOCITY`, and `W-VELOCITY` remain separate scalar layers; U and V retain their components along the local FDS X and Y axes. Matching U and V slices additionally produce one rotated UTM east/north `UV-VELOCITY` vector layer. For wildfire boundary output, qgis2fds prefers complete GEOM results over duplicate structured boundary results.

The importer needs `<chid>.fds`, `<chid>.smv`, and the result and topology files referenced by the Smokeview manifest. It does not import ordinary planar slices or cell-centred `BNDC` output. See the [import algorithm](Import_algorithm) for the full workflow.

## Does importing change the FDS case or QGIS project?

The FDS input and calculated result files are read-only inputs. Every run creates a unique `<chid>_qgis_results` directory and writes one persistent UGRID NetCDF file per imported dataset.

The mesh layers are added to the current project, but qgis2fds does not save the project automatically. Save it manually to retain the links. If the import fails late, no partial set of layers is added to the project, although files already written in that run's unique output directory can remain on disk.

## Why does an imported mesh also contain `Bed Elevation`?

`Bed Elevation` is a static dataset group created by the QGIS/MDAL UGRID provider for the mesh frame. It is not the only calculated result in the file. qgis2fds activates the imported scalar or vector group automatically; you can switch groups in `Layer Properties > Symbology` and use the Temporal Controller to select result times.

## Which FDS level-set mode does qgis2fds use?

qgis2fds 2.0.x always writes:

```fds
LEVEL_SET_MODE=1
```

Mode 1 simulates empirical surface-fire propagation with the Rothermel–Albini models. The supplied global wind is applied uniformly, without terrain effects. The level-set fire is simulated, but it is not coupled to the atmosphere: FDS does not solve terrain-modified atmospheric flow or fire heat-release feedback for this case.

Changing the generated input to another level-set mode changes the physical meaning and computational requirements of the case.

## Why should I save the QGIS project before exporting?

Relative paths such as `./FDS`, `./wind.csv`, and `./Landfire F13 landuse type.csv` are resolved from the directory containing the QGIS project. Remote raster downloads are also stored below that directory in `layers/`.

Save the project before exporting if you use relative paths or remote layers.

qgis2fds stores its parameter values in the project and marks the project as modified, but it never saves the whole QGIS project automatically.

## What happens when I select a remote DEM or landuse layer?

qgis2fds first creates a numeric, extent-limited local copy and then samples that copy. For WMS, WCS, and other rendered remote sources, it obtains the numeric data through the corresponding WCS coverage when available. Other remote numeric providers are read through their raw raster provider.

The download process is automatic:

1. qgis2fds reads the native CRS, grid, coverage extent, and resolution.
2. It transforms the required terrain-grid bounds to the source CRS.
3. It aligns the request to native pixels and adds a buffer where the source coverage permits it.
4. It downloads and validates a single-band numeric GeoTIFF.
5. It keeps the file in the project's `layers/` directory with a unique filename.
6. It adds a uniquely named, initially unchecked layer at the root of the QGIS Layers panel.
7. It changes the stored `dem_layer` or `landuse_layer` qgis2fds parameter to the new local layer.

The original remote layer remains linked, visible in the Layers panel, and unchanged.

## Are downloaded local raster copies reused?

The parameter selection is changed to the downloaded local layer. Therefore, another run using that selected local layer reads it directly and does not download it again.

If you explicitly select a remote layer again, qgis2fds always performs a fresh download and creates another uniquely named file and QGIS layer. It does not search for, cache, migrate, group, reuse, or deduplicate older downloads.

Save the QGIS project manually if you want its new local-layer links and parameter selections to persist after closing QGIS. The downloaded GeoTIFF files themselves remain on disk even if you do not save the project.

## Why can the exported domain be larger or appear rotated compared with the source extent?

The `extent_layer` supplies a geographic bounding box. qgis2fds transforms that box to a local UTM CRS selected from the domain origin. Its X axis follows UTM easting and its Y axis follows UTM grid north, so those axes can differ from the source layer's axes and from true north.

The exporter then makes two small expansions:

1. The transformed extent is expanded symmetrically to a whole number of square `pixel_size` terrain cells. There are no partial terrain pixels at the borders.
2. The FDS mesh domain is expanded symmetrically to a whole number of equal `cell_size` mesh cells, with a positive margin around the terrain.

The transformed bounding box itself is not rounded. The aligned terrain grid covers it, and the padded mesh domain covers the terrain grid.

For GEOM terrain, `EXTEND_TERRAIN=T` extends the edge terrain over the mesh margin. For OBST terrain, qgis2fds writes explicit edge strips and corner cells. The FDS horizontal domain is therefore fully covered in either representation.

See the [spatial grid and mesh diagram](Export_algorithm#stage-2-build-the-metric-terrain-grid) for a visual explanation.

## What is the difference between the three resolution parameters?

| Parameter | Controls | Main effect of a smaller value |
| :-- | :-- | :-- |
| `pixel_size` | DEM and landuse sampling, fire-cell classification, and terrain geometry | More terrain cells and a larger BINGEOM or OBST representation |
| `cell_size` | FDS `MESH` cell dimensions and `IJK` | More FDS cells and greater simulation cost |
| `tex_pixel_size` | Smokeview terrain-texture pixels | A larger PNG and more map-rendering work |

The terrain and mesh resolutions are independent. If `cell_size` is not supplied, qgis2fds uses `pixel_size`. Their ratio is reported in the assumptions so it can be reviewed with the generated case.

## How does qgis2fds choose the number of FDS meshes?

`nmesh` is the maximum permitted number of horizontal meshes, not a requested exact count.

qgis2fds examines integer X/Y mesh layouts whose product does not exceed `nmesh`. It favors balanced mesh proportions while also favoring greater use of the allowed mesh count. The selected meshes all have identical dimensions so they can be generated with one FDS `MULT` definition.

The final number can therefore be smaller than `nmesh`. For example, a particular domain aspect ratio may be represented better by fewer, more balanced meshes than by using the maximum.

## What does the domain origin control?

The `origin` is the point represented by X=0, Y=0 in the local FDS horizontal coordinate system. It is not a fire origin.

When supplied, the point is interpreted in the current QGIS project CRS. If it is omitted, qgis2fds uses the centre of the terrain extent. The point also determines the local UTM zone used for metric processing.

qgis2fds transforms the origin to WGS 84 and writes its latitude and longitude to `MISC`. It also calculates `NORTH_BEARING`, the clockwise angle from local UTM grid north to true north at that point.

## Should I export terrain as GEOM or OBST?

Prefer GEOM for new cases. It stores the triangulated terrain compactly in `<chid>_terrain.bingeom` and references it from the FDS input with:

```fds
&GEOM ID='Terrain', ..., IS_TERRAIN=T, EXTEND_TERRAIN=T /
```

Choose OBST only when you specifically need explicit obstruction namelists. OBST output writes one prism for every sampled terrain cell and additional edge and corner obstructions for the padded mesh boundaries. This can make the FDS input much larger.

An OBST export does not write a new BINGEOM file. A BINGEOM left by an earlier GEOM run may still remain in the output directory, but the new OBST input does not reference it.

## Is a landuse layer required?

No. A DEM-only export is valid. Without a landuse raster and catalog, qgis2fds assigns the built-in `INERT` surface to terrain code `0`.

If a landuse layer is selected, `landuse_type_filepath` is required. The CSV maps integer raster codes to complete FDS `SURF` namelists. Codes and `SURF ID` values must be unique.

An unknown sampled code produces a warning and uses code `0` when it exists, or otherwise the first catalog surface.

## How are fire polygons converted to terrain cells?

A fire layer is optional and requires no custom fields. qgis2fds transforms every usable polygon to the terrain CRS and classifies cells by their centre points.

The final two rows of the surface catalog provide the defaults:

- the penultimate row is applied to the one-`pixel_size` perimeter around a polygon;
- the final row is applied to the polygon interior.

If the fire layer contains numeric `bc_out` and `bc_in` fields, their feature values override the corresponding defaults. All perimeters are applied first and all interiors second, so actual polygon interiors take precedence where features overlap.

## What rules apply to the wind CSV?

The optional wind file has three columns: `Time`, `Speed`, and `Direction`. Values must be finite, speeds cannot be negative, and times must be strictly increasing. Duplicate times are rejected because FDS ramp coordinates must be unique.

qgis2fds writes one FDS ramp for speed and another for direction. Without a wind file, the generated case uses a constant zero-speed wind.

In `LEVEL_SET_MODE=1`, this wind is spatially uniform and is not modified by terrain.

## Which QGIS layers are used for the terrain texture?

There is no separate texture-layer parameter in qgis2fds 2.0.x. The exporter renders the currently visible, valid project layers in their QGIS layer order over the terrain extent. `tex_pixel_size` controls the PNG resolution.

Fresh remote-raster copies are added unchecked, so they do not unexpectedly alter the texture. Layer visibility, order, symbology, opacity, and blending can all affect the result.

Texture generation is skipped with a warning when no valid layer is visible, rendering fails, either image dimension would exceed 16,384 pixels, the image would exceed 100,000,000 pixels, or rendering takes longer than 60 seconds. This timeout allows export to continue when a visible remote layer is slow or unavailable. The FDS case is still written without `TERRAIN_IMAGE`.

## Which files are generated?

For a GEOM case with a successfully rendered texture, `fds_path` contains:

```text
<chid>.fds
<chid>_terrain.bingeom
<chid>_tex.png
```

An OBST export writes the terrain inside `<chid>.fds` and does not create a new BINGEOM companion. The texture PNG is optional in both cases.

The FDS file includes the case header, time range, geographic origin, calculated `NORTH_BEARING`, fixed `LEVEL_SET_MODE=1`, meshes, surfaces, wind, wildfire diagnostic outputs, terrain, optional user text, and `TAIL`.

## Where can I find diagnostic information?

The Processing feedback contains searchable messages prefixed with `[qgis2fds]`. They identify the six export stages and report parameters, layer names, CRSs, terrain dimensions, mesh dimensions, sampled ranges, output paths, file sizes, and the stage and exception type when a failure occurs.

The assumptions shown in Processing feedback are also written as comments at the beginning of the generated FDS file. They include the QGIS file and date, local CRS, domain origin and OpenStreetMap link, true-north bearing, selected layers and support files, terrain and mesh dimensions, resolution ratio, ignition-cell count, and fire perimeter/interior codes.

When requesting support, include the complete Processing log and the assumptions header from the generated FDS input. See [Recover from errors](Recover-from-errors) for additional guidance.

The importer uses the same `[qgis2fds]` prefix and reports five stages, the calculated UTM CRS and rotation, manifest contents, imported mesh sizes, dataset counts, output directory, and incomplete trailing frames. Include its complete log, `<chid>.fds`, and the relevant section of `<chid>.smv` when reporting an import problem.

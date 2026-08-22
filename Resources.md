> :information_source: Updated to qgis2fds 2.0.x

This page collects primary references for qgis2fds, QGIS, FDS, LANDFIRE data, and the wildfire spread models used by the plugin.

## qgis2fds

* [qgis2fds source repository](https://github.com/firetools/qgis2fds)
* [Report a problem or request an improvement](https://github.com/firetools/qgis2fds/issues)
* [qgis2fds in the QGIS plugin repository](https://plugins.qgis.org/plugins/qgis2fds/)

## FDS and Smokeview

* [FDS and Smokeview home page](https://pages.nist.gov/fds-smv/)
* [Download FDS and Smokeview](https://pages.nist.gov/fds/downloads.html)
* [FDS and Smokeview manuals](https://pages.nist.gov/fds-smv/manuals.html), including the FDS User Guide, Technical Reference Guide, Verification Guide, Validation Guide, and Smokeview guides
* [FDS source code](https://github.com/firemodels/fds)
* [FDS community discussions](https://github.com/firemodels/fds/discussions)

Use the FDS User Guide for the supported input syntax and wildfire-model instructions. The verification and validation guides describe the supplied test cases and the evidence supporting the model.

## QGIS

* [QGIS 4.2 documentation](https://docs.qgis.org/4.2/en/docs/)
* [A gentle introduction to GIS](https://docs.qgis.org/4.2/en/docs/gentle_gis_introduction/)
* [QGIS User Guide](https://docs.qgis.org/4.2/en/docs/user_manual/)
* [Coordinate reference systems and map projections](https://docs.qgis.org/4.2/en/docs/user_manual/working_with_projections/working_with_projections.html)
* [WMS, WMTS, and WCS client support](https://docs.qgis.org/4.2/en/docs/user_manual/working_with_ogc/ogc_client_support.html)
* [QGIS Processing framework](https://docs.qgis.org/4.2/en/docs/user_manual/processing/intro.html)

## LANDFIRE

* [LANDFIRE data access](https://landfire.gov/data), including web services and downloadable products
* [LANDFIRE help and data-service information](https://landfire.gov/help)
* [LANDFIRE Map Viewer](https://www.landfire.gov/viewer/)

Check the product year, geographic coverage, coordinate reference system, resolution, units, and fuel-model classification before using a LANDFIRE layer in a simulation.

## Wildland fire spread and fuel models

* Richard C. Rothermel, 1972, [*A mathematical model for predicting fire spread in wildland fuels*](https://research.fs.usda.gov/treesearch/32533)
* Hal E. Anderson, 1982, [*Aids to determining fuel models for estimating fire behavior*](https://research.fs.usda.gov/treesearch/6447)
* Joe H. Scott and Robert E. Burgan, 2005, [*Standard fire behavior fuel models: a comprehensive set for use with Rothermel's surface fire spread model*](https://research.fs.usda.gov/treesearch/9521)
* Patricia L. Andrews, 2018, [*The Rothermel surface fire spread model and associated developments: A comprehensive explanation*](https://research.fs.usda.gov/treesearch/55928)

These references explain the Rothermel surface-fire spread model and the standard fuel-model sets represented by the surface catalog used by qgis2fds.

## Related tools

* [BFDS (former BlenderFDS)](https://firetools.org/bfds/), a Blender add-on for creating and managing FDS input models and geometry

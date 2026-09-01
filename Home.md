> :information_source: Updated to qgis2fds 2.0.x

![qgis2fds](p/web/logo.png)

qgis2fds is an open-source [QGIS](https://qgis.org/) Processing plugin that exports georeferenced terrain and wildfire inputs to a working [NIST Fire Dynamics Simulator (FDS)](https://pages.nist.gov/fds-smv/) case for wildfire simulation and atmospheric dispersion of fire pollutants, and imports selected FDS results as temporal QGIS mesh layers.

The exporter builds an aligned metric terrain grid from a DEM and an extent layer. It can also classify landuse and ignition polygons, apply a global wind schedule, append user-supplied FDS text, and export terrain as the preferred binary GEOM representation or as explicit OBST namelists. After FDS runs, the importer georeferences AGL slices and wildfire boundary results and adds each dataset as a separate temporal mesh layer.

| [Install qgis2fds](Install) | [Create your first case](Quickstart) | [Import FDS results](Import_algorithm) |
| :---: | :---: | :---: |

Plugin releases and package downloads are listed in the [official QGIS plugin repository](https://plugins.qgis.org/plugins/qgis2fds/). The source code is maintained in the [qgis2fds GitHub repository](https://github.com/firetools/qgis2fds).

| [Ask a question in <br>GitHub Discussions](https://github.com/firetools/qgis2fds/discussions) | [Submit an <br>issue](https://github.com/firetools/qgis2fds/issues) |
| :---: | :---: |

***

The development of *qgis2fds* has been funded by a grant
from the Italian Ministry of Foreign Affairs and International Cooperation.

![MAECI](p/web/logo-maeci.jpeg)

#### 2021-06-30: [qgis2fds 0.61](https://github.com/firetools/qgis2fds/releases/tag/v0.61)

 * Fixed macOS bug
 * Slightly improved the algorithm speed

***

#### 2021-03-31: [qgis2fds 0.57](https://github.com/firetools/qgis2fds/releases/tag/v0.57)

 * Improved precision of dem sampling
 * Better placement of FDS terrain extent (GEOM) over FDS domain (MESH)
 * Added hidden debug mode for extents

***

#### 2021-03-25: [qgis2fds 0.56](https://github.com/firetools/qgis2fds/releases/tag/v0.56)

 * Improved user feedback, now the process progress is clearly displayed

***

#### 2021-03-24: [qgis2fds 0.55](https://github.com/firetools/qgis2fds/releases/tag/v0.55)

 * Circumvented a qgis bug when transforming user input to WGS84

***

#### 2020-09-30: [qgis2fds 0.54](https://github.com/firetools/qgis2fds/releases/tag/v0.54)

 * Improved IJK generation
 * Corrected WIND to easily show a result 
 * Corrected a little bug from shortlived 0.52 and 0.53 releases.

***

#### 2020-09-30: qgis2fds 0.52

 * Updated FDS output, according to current state of levelset development. `FDS GEOM BINARY_NAME` and `READ_BINARY=T` parameters were removed from FDS in favor of `BINARY_FILE`.
 * Added `RGB` to `SURF` to temporary facilitate importing to BlenderFDS.

***

#### 2020-07-29: qgis2fds 0.50

 * Updated FDS output, according to current state of levelset development.
 * Moved geometric routines to numpy for speed and efficiency.
 * Improved sanity checks for user input data, better safe than sorry.
 

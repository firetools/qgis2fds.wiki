WORK IN PROGRESS

This wiki page contains the most frequently asked questions on *qgis2fds*.

## Why is the exported FDS terrain (GEOM) larger and rotated compared to the FDS domain (MESH)? 

The goals of the qgis2fds algorithm are the following:

* the FDS domain y-axis should point to the North direction;
* the final CRS should be metric and minimize distortion at a local scale (100km), all over the world;
* the FDS terrain (GEOM) should completely cover the FDS domain (MESH);
* the terrain should precisely match the digital elevation model data;

The following picture shows the way these goals are reached.

![](images/qgis2fds_explained.png)
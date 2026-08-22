> :information_source: Updated to qgis2fds 1.0

This wiki page contains the most frequently asked questions on *qgis2fds*.

## Why is the exported FDS terrain (GEOM) larger and rotated compared to the FDS domain (MESH)? 

The goals of the *qgis2fds* algorithm are the following:

1. the FDS domain y-axis should point to the North direction;
2. the final CRS should be metric and minimize distortion at a local scale (100km), all over the world;
3. the FDS terrain (GEOM) should completely cover the FDS domain (MESH);
4. the terrain geometry should precisely match the digital elevation model data;

The first two goals are obtained by transforming the user CRS to to the locally optimized [UTM](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system) CRS. The third goal is reached by exporting an FDS terrain extension that is sligthly larger than the user selected FDS domain. The fourth goal implied creating a sampling grid perfectly matching the DEM data; but thanks to the new DEM interpolation feature, this requirement is now much less stringent. 

As the user CRS (used for the original terrain DEM) and the new UTM CRS (used for the exported domain) are likely different, the exported FDS terrain (GEOM) may be larger and rotated compared to the FDS domain (MESH).

The following picture shows the way these goals are reached.

![](p/quickstart/qgis2fds_explained.png)

## How does *qgis2fds* choose the best number of FDS MESHes?

The user sets `nmesh`, the maximum number of FDS MESHes, depending on the hardware that is going to run the simulation in parallel.
If the domain sizes are `xd` and `yd` meters long, the number of `MESH`es along the x and y axis `nmesh_x` and `nmesh_y` are calculated like this:

```python
r = xd / yd
nmesh_y = round(sqrt(nmesh / r))
nmesh_x = int(nmesh / nmesh_y)
```

The actual number of exported `FDS MESH`es is then:

```python
nmesh_x * nmesh_y <= nmesh
```

And their base shape is as squared as reasonable.

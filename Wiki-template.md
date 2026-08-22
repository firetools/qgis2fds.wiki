> :information_source: Updated to qgis2fds 2.0.x _or whatever_

This wiki page is a template for writing qgis2fds documentation.
This initial paragraph of your wiki page should contain a quick summary of the page content.
No title should be provided.

If your new page depends on a specific qgis2fds version, add the ```> :information_source:``` on top of it.

## This is the first paragraph

This is the first paragraph of your text. Start with a _level two_ title (`## Title`).

### This is a sub-paragraph

This is its text. It has a _level three_ title (`### Title`).

## UPPER and lowercase

The QGIS application, the FDS solver, and FDS namelists (eg. `GEOM`) are always UPPERCASE.

But the _qgis2fds_ plugin is lowercase.

## How to add QGIS UI elements

This is a file name `golden_gate.gqs`, this is a QGIS menu `Layer > Data Source Manager`, a QGIS button `New`.

## How to add links

Here are some examples of explanatory links: 

> [LANDFIRE](https://landfire.gov/) (Landscape Fire and Resource Management Planning Tools) is a shared program ...

> If you are curious, [This Wikipedia page](https://en.wikipedia.org/wiki/Web_Mercator_projection) explains ...

A definition:

> A QGIS project is composed of geographic *data layers*. Each data layer is projected on the map according to its *coordinate reference system* (CRS). Your QGIS project also has an associated CRS.

This is a link to another wiki page: the [Install wiki page](install)

This is a link to an external page:  [QGIS User Guide](https://docs.qgis.org/3.10/en/docs/user_manual/index.html).

This is a link to a project directory: [`landuse_types` directory](https://github.com/firetools/qgis2fds/tree/master/landuse_types).

## How to add tables

Here is a table:

| Parameter | Description | Example |
| :--- | :--- | :--- |
| FDS case identificator (CHID) | Set the name of the FDS case; this string is used as FDS case filename and as `HEAD` and `GEOM` namelist identificator `ID`s. | `case` string |
| Save in folder | Set the destination folder of all the exported files of the FDS case. You can also use a path relative to the *.qgz file | `./fds_case` path |

## How to include pictures

Here is how you insert your pictures in the wiki page:

![](p/quickstart/Golden-Gate.jpg)

Put your picture files in a separate directory in the `p/other` path.

If you want to include screenshots, add red arrows or circles to show specific features:

![](p/quickstart/QGIS-dem-layer-select-CRS.png)

## How to include code

Here is how you can insert some code:

```python
Landuse,SURF
0,"&SURF ID='NA' RGB=255,255,255 /"
1,"&SURF ID='A01' RGB=255,254,212 VEG_LSET_FUEL_INDEX=1 /"
2,"&SURF ID='A02' RGB=255,253,102 VEG_LSET_FUEL_INDEX=2 /"
...
99,"&SURF ID='Barren' RGB=133,153,156 /"
1000,"&SURF ID='Ignition' VEG_LSET_IGNITE_TIME=0. COLOR='RED'" /
1001,"&SURF ID='Burned' RGB=20,20,20 /"
```

## How to add lists

Here is a bulleted list:

* the two last lines of the file should always ... ;
* the attribute value integers should be ...;
* the last item of the list.

Here is a numbered list:

1. the two last lines of the file should always ... ;
1. the attribute value integers should be ...;
1. the last item of the list.

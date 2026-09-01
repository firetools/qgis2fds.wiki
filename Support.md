> :information_source: Updated to qgis2fds 2.0.x

This page explains where to obtain help and what information to provide when reporting a qgis2fds problem.

## Before asking for help

First:

* read the [Quickstart](Quickstart), [FAQ](FAQ), and [Recover from errors](Recover-from-errors) pages;
* search [qgis2fds Discussions](https://github.com/firetools/qgis2fds/discussions) and [existing issues](https://github.com/firetools/qgis2fds/issues);
* reproduce the problem with the current qgis2fds release and a small copy of the case;
* determine whether the failure occurs while exporting with qgis2fds, while running FDS, or while importing calculated results.

A small reproducible case is usually more useful than a long description. Remove unrelated layers and reduce the terrain extent while preserving the problem.

## Ask a usage question

Use [qgis2fds Discussions](https://github.com/firetools/qgis2fds/discussions) for questions about plugin installation, input preparation, export or import settings, and normal workflows.

Questions about FDS input syntax, numerical modelling, or solver behavior may be better suited to the [FDS discussion forum](https://github.com/firemodels/fds/discussions). General QGIS questions belong in the [QGIS support channels](https://qgis.org/resources/support/).

The qgis2fds community is maintained by volunteers. Describe the problem clearly and allow time for someone familiar with that part of the workflow to respond.

## Submit a bug report

Use the [qgis2fds issue tracker](https://github.com/firetools/qgis2fds/issues) when the plugin crashes, generates incorrect output, rejects valid input, or behaves differently from its documentation.

Before opening an issue, search both open and closed issues. If the problem has not been reported, include:

* a short descriptive title;
* the exact steps required to reproduce it;
* what you expected and what happened instead;
* the complete QGIS and qgis2fds version information;
* the complete Processing log, starting with the relevant `Algorithm 'Export FDS case' starting…` or `Algorithm 'Import FDS results' starting…` line and including all `[qgis2fds]` messages;
* the generated FDS file and FDS error output when the problem appears during simulation;
* a minimal QGIS project and the smallest required input layers, surface catalog, wind file, appended text file, or FDS result set.

Do not copy only the final error line. The parameter list and earlier diagnostic messages normally identify the active layer, CRS, grid, download, or output stage.

For a remote-layer failure, also identify the QGIS provider type, service URL, and coverage name. Remove passwords, access tokens, personal paths, and other credentials before posting logs or project files.

For an import failure, include `<chid>.fds`, the relevant portions of `<chid>.smv`, the names of the referenced result files, and whether FDS had completed. Large binary result files should be reduced or shared only when requested.

After a fix is released, please retest the original case and report whether the issue is resolved.

## Sharing files responsibly

Share only data that you are permitted to redistribute. Do not post copyrighted, confidential, personal, security-sensitive, or licensed third-party material to GitHub Discussions or the issue tracker without authorization.

If the original data cannot be shared, create a synthetic or reduced example that reproduces the same behavior. Clearly state any changes made while reducing the case.

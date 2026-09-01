> :information_source: Updated to qgis2fds 2.0.x

## Requirements

- QGIS;
- FDS and Smokeview only if you want to run and visualize the exported case.

## Install from the QGIS plugin repository

When QGIS offers a compatible qgis2fds 2.0.x release:

1. Start QGIS.
2. Open `Plugins > Manage and Install Plugins`.
3. Search for `qgis2fds`.
4. Select qgis2fds and click `Install Plugin`.

QGIS installs and enables the release from the [official QGIS plugin repository](https://plugins.qgis.org/plugins/qgis2fds/).

![Manage install plugins](p/install/QGIS-manage_install_plugins.png)

## Install from a ZIP package

Use this method when you already have a qgis2fds plugin package.

1. Open `Plugins > Manage and Install Plugins`.
2. Select `Install from ZIP`.
3. Select the `qgis2fds-x.y.z.zip` package without extracting it.
4. Click `Install Plugin`.

![Install from zip](p/install/QGIS-install_plugin_zip.png)

## Verify the installation

Open the QGIS `Processing Toolbox`. The following algorithms should be available:

```text
NIST FDS
├── Export FDS case
└── Import FDS results
```

![Processing toolbox](p/install/QGIS-Processing_Toolbox.png)

You can also confirm that qgis2fds is enabled and displays the right version in `Plugins > Manage and Install Plugins > Installed`.

If QGIS reports the plugin as invalid, copy the complete error message and file an issue in the [qgis2fds issue tracker](https://github.com/firetools/qgis2fds/issues).

![Verify installation](p/install/QGIS-verify_installation.png)

## Update or remove

Use `Plugins > Manage and Install Plugins` to update, disable, or uninstall qgis2fds. QGIS offers only releases compatible with the installed QGIS version.

See [Release notes](Release-notes) for changes between qgis2fds versions.

## Install a stable version from the official QGIS plugins repository

The *qgis2fds* plugin is one of the QGIS official centrally managed [plugins](http://plugins.qgis.org/plugins/qgis2fds/).

To begin using this plugin, you need to download, install, and activate it as described in the relevant [QGIS documentation](https://docs.qgis.org/3.10/en/docs/training_manual/qgis_plugins/fetching_plugins.html).

If you do not find qgis2fds in the list of available plugins, and take a look to the [software requirements](Software-requirements).

## Install a *static* development version from this GitHub repository

If you want to test brand new features, and you are Git savvy, then you can clone the `firetools/qfds2fds` repository to your QGIS plugins folder. Below we will show exactly where. This would allow you to stay up to date with the latest qgis2fds development by simply updating your repository.

If you do not have Git installed on your computer, you can simply download a zip file and uncompress it into your plugins directory.  This is the method we will show in this tutorial.

> The following notes were developed on macOS (Catalina) but have been verified with Windows 10 and Linux.  If you find anything unclear, please submit an [Issue](https://github.com/firetools/qgis2fds/issues).


### Step 1: Download the plugin

Go to the GitHub home page of the [firetools/qgis2fds](https://github.com/firetools/qgis2fds) repository and click on `Download ZIP`.

![](images/QGIS-Download_ZIP_2.png)

You will now have a file called `qgis2fds-master.zip` in your `~/Downloads/` directory.

```
$ ls -ltr ~/Downloads/*.zip
/Users/rmcdermo/Downloads/qgis2fds-master.zip
```

### Step 2: Install the plugin

Open QGIS and click on the Plugins tab at the top of the application.  Click `Manage and Install Plugins...`.  On the left of the window, click `Install from ZIP`.  Either type the path to the zip file in the `ZIP file:` field or browse to the directory where the zip file is located (click box with `...` on the right of the `ZIP file:` field) and select the `qgis2fds-master.zip` file.  Click the `Open` button and you should see a window like the one below.

![](images/QGIS-install_plugin_zip.png)

Simply click `Install Plugin`.

### Step 3: Verify installation

On the left side of the window, click `Installed`.  You should see the qgis2fds plugin listed and checked, indicating it has been successfully installed.

![](images/QGIS-verify_installation.png)

Close the Plugins tab and click the Processing tab along the top of the QGIS application.  Select `Toolbox`.  If the plugin has been installed correctly, you will see an `Export to NIST FDS` option in the window.

![](images/QGIS-Processing_Toolbox.png)

## Install a *live* development version from this GitHub repository

If you want to stay on the edge and work with a clone of the repository, you will need to know where to put it.

In QGIS go to menu `Settings > User profiles > Open active profile folder`, and from there navigate to the `python > plugins` folder. This is the right location for the clone of the qgis2fds repository. Note that, if installing the first plugin yourself, you may need to create the `plugins` directory.

For example, on macOS you can open a terminal and create the `plugins` directory by typing:
```
$ cd ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/
$ mkdir plugins
```

Next, if Git is already installed, get into your plugins directory and clone the `qgis2fds` repository as follows:
```
$ cd ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/
$ git clone git@github.com:firetools/qgis2fds.git
```

If QGIS is open, close it and reopen.  Then go to the Plugins tab and `Manage and Install Plugins...`.  Click the `Installed` tab on the left of the window.  You should see the qgis2fds plugin available to install.  Proceed with installation by checking the box.

## From QGIS Python Plugins Repository

To make installation extremely easy, QGIS2FDS has been added to the list of QGIS centrally managed plugins [here](http://plugins.qgis.org/plugins/qgis2fds/).  To install, open QGIS, go to the Plugins tab and "Manage and Install Plugins...".  Search for "qgis2fds" in the field at the top of the window and select it.  Click "Install Plugin". All set!

If you do not find qgis2fds in the list, enable experimental plugins in the plugins settings.

## From QGIS2FDS GitHub Repository

The following notes were developed on macOS (Catalina) but have been verified with Windows 10 and Linux.  If you find anything unclear, please submit an [Issue](https://github.com/firetools/qgis2fds/issues).

If you are Git savvy then you can clone the `firetools/qfds2fds` repository to your `QGIS` plugins folder (below we will show exactly where).  This would allow you to stay up to date with the latest `QGIS2FDS` development by simply updating your repository.

If you do not have Git installed on your computer, you can simply download a zip file and uncompress it into your plugins directory.  This is the method we will show in this tutorial.

### Step 1: Download the plugin

Go to the GitHub home page of the [firetools/qgis2fds](https://github.com/firetools/qgis2fds) repository and click on "Download ZIP".

![](images/QGIS-Download_ZIP_2.png)

You will now have a file called `qgis2fds-master.zip` in your `~/Downloads/` directory.

```
$ ls -ltr ~/Downloads/*.zip
/Users/rmcdermo/Downloads/qgis2fds-master.zip
```

### Step 2: Install the plugin

Open QGIS and click on the Plugins tab at the top of the application.  Click "Manage and Install Plugins...".  On the left of the window, click "Install from ZIP".  Either type the path to the zip file in the "ZIP file:" field or browse to the directory where the zip file is located (click box with "..." on the right of the "ZIP file:" field) and select the "qgis2fds-master.zip" file.  Click "Open".  You should see a window like the one below.
![](images/QGIS-install_plugin_zip.png)
Simply click "Install Plugin".

### Step 3: Verify installation

On the left side of the window, click "Installed".  You should see the `QGIS2FDS` plugin listed and checked, indicating it has been successfully installed.
![](images/QGIS-verify_installation.png)

Close the Plugins tab and click the Processing tab along the top of the QGIS application.  Select "Toolbox".  If the plugin has been installed correctly, you will see an "Export to NIST FDS" option in the window.
![](images/QGIS-Processing_Toolbox.png)

## Installing the plugin by cloning the repository

If you want to work with a clone of the repository, you will need to know where to put it.  On macOS, application files are usually stored in a difficult to find location in the user's home directory:
`~/Library/Application Support/`.  If the `~/Library/` directory is [hidden in your Finder window](https://setapp.com/how-to/show-hidden-files-on-mac), hit `Shift+Command+Period` (Catalina).

The QGIS Python plugins are stored in `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/`.  Note, if installing the first plugin yourself (e.g., via a clone like we are doing here) you may need to create the `plugins` directory.  If you do not see one, then either navigate to the python directory of QGIS and click "New Folder" or open a terminal and do
```
$ cd ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/
$ mkdir plugins
```

Next, `cd` into your plugins directory and clone the `qgis2fds` repository (you need to have Git installed):
```
$ cd ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/
$ git clone git@github.com:firetools/qgis2fds.git
```

If QGIS is open, close it and reopen.  Go to the Plugins tab and "Manage and Install Plugins...".  Click "Intalled" on the left of the window.  You should see `QGIS2FDS` available.  Check the box.


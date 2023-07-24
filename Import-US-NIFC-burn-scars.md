This wiki page describes how to import [US NIFC](https://www.nifc.gov/) burn scars to a QGIS layer.

> [NIFC](https://www.nifc.gov/) (National Interagency Fire Center), located in Boise, Idaho, is the US support center for wildland firefighting. Eight different agencies and organizations are part of NIFC. Decisions are made using the interagency cooperation concept because NIFC has no single director or manager.

## Add perimeter from a historic fire to your QGIS layers

* Browse the [US NIFC geographic data repository](https://data-nifc.opendata.arcgis.com/)

* Click on `Historical Wildland Fires`

* Choose a specific set of data. For this tutorial, we will be using "Historic Perimeters Combined 2000-2018 GeoMAC"

![](p/other/nifc_scars/geoMAClink.png)

Zoom in on the area you are interested in. For this tutorial, we are interested in the Chimney Tops 2 fire that occurred near Gatlinburg, Tennessee, in 2016. You should see something like this:

![](p/other/nifc_scars/refFire.png)

where each shaded region represents the extent of a fire that occurred sometime between 2000 and 2018. 

* Once you have found your specific fire perimeter, click the blue link labeled `I want to use this` at the bottom left, as shown in the picture above.

* Click on `View API Resources` and copy the `GeoJSON` link.

![](p/other/nifc_scars/GeoJSONlink.png)

* In your QGIS session, right click on `ArcGIS REST Servers` and click on `New Connection...`

* Name it "Fire Database" or something similar and paste the URL copied from the NIFC website with everything past ".../FeatureServer" removed.

![](p/other/nifc_scars/remove.png)

* Now drag the layer (US_HIST_FIRE_PERIMTRS_2000_2018_DD83) under the Fire Database connection created in the previous step into the map layers directly beneath the browser.

![](p/other/nifc_scars/drag.png)

* Right-click on the layer entry and select "Properties..." at the bottom. Select "Symbology" on the left. At the top, choose "Catagorized" and just below that, "uniquefireidentifier". Click the green + sign near the bottom and add under "Value" the "uniquefireidentifier" which you obtain from the "Historic Perimeters Combined 2000-2018 GeoMAC" database. These parameters are found by clicking on the fire perimeter of interest. 

![](p/other/nifc_scars/Layer_Properties.png)

![](p/other/nifc_scars/uniquefireidentifier.png)

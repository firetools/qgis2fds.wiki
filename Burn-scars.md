## Add perimeter from a historic fire to your QGIS layers

* Go to https://data-nifc.opendata.arcgis.com/ 

* Click on "Historical Wildland Fires"

* Choose a specific set of data. For this tutorial, we will be using "Historic Perimeters Combined 2000-2018 GeoMAC"

![image](./geoMAClink.PNG)
![](p/geoMAClink.PNG)

Zoom in on the area you are interested in. For this tutorial, we are interested in the Chimney Tops 2 fire that occurred near Gatlinburg, Tennessee, in 2016. You should see something like this:

![image](./refFire.PNG)
![](p/refFire.PNG)

where each shaded region represents the extent of a fire that occurred sometime between 2000 and 2018. 

* Once you have found your specific fire perimeter, click the blue link labled "I want to use this" at the bottom left as shown in the picture above.

* Click on "View API Resources" and copy the "GeoJSON" link.

![image](./GeoJSONlink.PNG)
![](p/GeoJSONlink.PNG)

* In your QGIS session, right click on "ArcGIS REST Servers" and click on "New Connection..."

* Name it "Fire Databse" or something similar and paste the URL copied from the NIFC website with everything past ".../FeatureServer" removed.

![image](./remove.PNG)
![](p/remove.PNG)

* Now drag the layer (US_HIST_FIRE_PERIMTRS_2000_2018_DD83) under the Fire Database connection created in the previous step into the map layers directly beneath the browser.

![image](./drag.PNG)
![](p/drag.PNG)

* Right-click on the layer entry and select "Properties..." at the bottom. Select "Symbology" on the left. At the top, choose "Catagorized" and just below that, "uniquefireidentifier". Click the green + sign near the bottom and add under "Value" the "uniquefireidentifier" which you obtain from the "Historic Perimeters Combined 2000-2018 GeoMAC" database. These parameters are found by clicking on the fire perimeter of interest. 

![image](./Layer_Properties.PNG)
![](p/Layer_Properties.PNG)

![image](./uniquefireidentifier.PNG)
![](p/uniquefireidentifier.PNG)

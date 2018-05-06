# Temperature in Home-brewing

The main factor to success in home-brewing is the control over the temperature.
During the mashing process malt and water are heated to various temperature levels, so different enzymes can work in their optimal temperature range.

E.g.  
at 60-65°C the β-Amylase turns starch to Maltose.  
at 70-75°C the α-Amylase turns starch to Dextrin. 

While Maltose is a sugar that yeast can convert to alcohol and CO2, the yeast is not able to consume Dextrin. This means that holding a higher temperature for a longer time has a direct impact on taste as the product becomes sweeter.

Another example is the infusion water. Hotter water is able to solve remaining sugars more effective, but at 78°C it will also solve proteins, which can make the beer cloudier. So, it should be heated to a temperature between 70-78°C.

Cooking the wort is important for different reasons. E.g. getting rid of DMS or turning alpha-acids from the hop to iso-alpha-acids that are making the beer bitter. While during cooking the temperature should be constantly around 100° the duration is also very important.

After cooking the wort is cooled down and the real work (of the yeast) begins. Different yeast strains have different requirements regarding the temperature and even in the normal operating range of a yeast the temperature has a huge influence on the taste.

Finally (as most people probably know) also the drinking temperature is an important factor for the optimal taste.

## The project / IoT for home-brewing

While home-brewers have different tools to control the temperature, there is normally no solution in place to monitor the temperature and raise alerts if something goes wrong.

[[img/TempControl.jpg]]
*From left to right: Analog temperature control for water kettle, IncBird to control the fermentation and keezer, Power-control for cooking, digital mash control*

To measure the actual temperature and save the measurements of the complete brewing process a RaspberryPi 3 and 5 temperature sensors (DS18B20) have been installed.

[[img/IMG_20180118_222637_resized_20180118_104458215.jpg]]
*Test setup with 5 DS18B20 connected via a breadboard to the GPIO form the Raspberry Pi*

The DS18B20 is a 1-wire sensor. All sensors could be connected to 5V, GND and a data pin. 
To use a single board computer like the RaspberryPi as edge device the Predix portfolio contains [Predix Machine](https://www.predix.io/services/service.html?id=1185). With Predix Machine an OSGI container is deployed to the edge device and the device can be managed and updated remotely via Edge Manager.
As this specific use case did not required a centralised edge-device management [PredixPy](https://github.com/PredixDev/predixpy) was used instead of Predix Machine.
The usage of Python made it very easy to get the values from the temperature sensors and streaming it to a [Predix Time Series micro-service](https://www.predix.io/services/service.html?id=1177) was done by PredixPy.
So, the complete code for the edge device could be reduced to a few lines of Python code and a manifest containing the Predix connection parameters.
Every DS18B20 has a unique address that is send with each measurement. To distinguish between the sensors these addresses have to be added to the PredixPy Manifest.

```
---
applications:
- name: PredixBrewPi
env:
  PREDIX_APP_CLIENT_ID: app_client
  PREDIX_APP_CLIENT_SECRET: <Predix UAA client password>
  PREDIX_DATA_TIMESERIES_INGEST_URI: wss://gateway-predix-data-services.run.aws-usw02-pr.ice.predix.io/v1/stream/messages
  PREDIX_DATA_TIMESERIES_INGEST_ZONE_ID: <Predix time series zone id>
  PREDIX_DATA_TIMESERIES_QUERY_URI: https://time-series-store-predix.run.aws-usw02-pr.ice.predix.io
  PREDIX_DATA_TIMESERIES_QUERY_ZONE_ID: <Predix time series zone id>
  PREDIX_SECURITY_UAA_URI: https://<Predix UAA zone id>.predix-uaa.run.aws-usw02-pr.ice.predix.io
  MASH_KETTLE: 0517c1b589ff
  WORT_KETTLE: 0417c1de63ff
  WATER_KETTLE: 0517c1fe95ff
  FERMENTER: 0417c1edbeff
  KEEZER: 0517c1a4f1ff

services:
- brew_ts
```


After the setup was tested successfully the RasperryPi and temperature sensors have been installed in the brewery.
[[img/MyLittleBrewery.jpg]]
*Mash tun (left), Water kettle (middle, top), Wort kettle (middle, bottom), Fermentation cask (right)*

To protect the DS18B20 thermowells have been used.
[[img/WaterkettleSensor.jpg]]
*Thermowell in the water kettle*

Of cause also the temperature of the drinkable beer in the keezer is monitored.
[[img/KeezerSensor.jpg]]
*Keezer - Freezer with an IncBird temperature control*

Heard of the monitoring system is installed in an industrial casing and XLR plugs have been used to connect the sensors to the system.
[[img/PredixBrewPi.jpg]]

# Frontend

While the scope of this project (PredixBrewPi) is to capture sensor data and push it to the Predix Timeseries Service, there is another project (PredixBrewApp) to display the timeseries data.
PredixBrewApp is a Single Page Application (SPA), that uses Polymer for the UI and a Node.js/Express server in the backend (everything included in the Predix WebApp Starter).

The app can show the charts during a brewing process or display the current values and warnings if a temperature tag is not in the expected range.

[[img/verlauf.png]]
*Combined graph of all temperature sensors during the brewing process*

[[img/warnings.png]]
*Most temperatures are not in the expected range as the brewing process has not started*

As alternative to the development of a SPA, it is also possible to use a low-code approach to display the data from a Predix Timeseries. The graph below was created with Predix Studio that can connect to the same Predix Timeseries service.


[[img/PredixStudio.jpeg]]
*Screenshot from a Predix Studio app - with additional timeline events*
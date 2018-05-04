# Temperature in Home-brewing

The main factor to success in home-brewing is the control over the temperature.
During the meshing malt and water are heated to various temperature levels, so different enzymes of the malt can work in their optimal temperature range.

E.g. 
At 60-65°C the β-Amylase turns starch to Maltose.
At 70-75°C the α-Amylase turns starch to Dextrine.
While Maltose is a sugar that yeast can convert to alcohol and CO2, the yeast is not able to consume Dextrine. This means that holding a higher temperature for a longer time has a direct impact on taste as the product becomes sweeter.

Another example is the infusion water. Hotter water is able to solve remaining sugars more effective, but at 78°C it will also solve proteins, which can make the beer more cloudy. So the it should be heated to a temperature between 70-78°C.

Cooking the wort is important for different reasons. E.g. getting rid of DMS or turning alpa-acids from the hop to iso-alpha-acids that are making the beer bitter. While during cooking the temperature is around 100° the duration is also very important.

After cooking the wort is cooled down and the real work (of the yeast) begins. Different yeast strains have different requirements regarding the temperature and even in the normal operating range of a yeast the temperature has a huge influence on the taste.

Finally (as most people probably know) also the drinking temperature is important for the optimal taste.

## The project / IoT for home-brewing

While home-brewers normally have different tools to control the temperature, there is normally no solution in place to monitor the temperature and raise alerts if something goes wrong.

[[img/TempControl.jpg]]
*From left to right: Analog temperature control for water kettle, IncBird to control the fermentation and keezer, Power-control for cooking, digital mesh control*

To measure the actual temperature and save the measurements for the complete brewing process a RaspberryPi 3 and 5 temperature sensors (DS18B20) have been installed.

[[img/IMG_20180118_222637_resized_20180118_104458215.jpg]]
*Test setup with 5 DS18B20 connected via a breadboard to the GPIO form the Raspberry Pi*

The DS18B20 is a 1-wire sensor. All sensors could be connected to 3.3V, GND and only one data pin. 
To use a single board computer like the RaspberryPi as edge device the Predix portfolio [Predix Machine](https://www.predix.io/services/service.html?id=1185. With Predix Machine an OSGI container is deployed to the edge device and it can be managed and updated via Edge Manager.
As this specific use case did not required an edge-device management [PredixPy](https://github.com/PredixDev/predixpy) was used instead of Predix Machine.
The usage of Python made it very easy to get the values from the temperature sensors and streaming it to a [Predix Time Series micro-service](https://www.predix.io/services/service.html?id=1177) was done by PredixPy.
So the complete code for the edge device could be reduced to a few lines of Python code and a manifest containing the Predix connection parameters.
Every DS18B20 has a unique address that is send with each measurement. To distinguish between the sensors (all connected to a single data pin) these addresses have to be added to the PredixPy Manifest.

After the setup was tested successfully the RasperryPi and temperature sensors have been installed in the brewery.
[[img/MyLittleBrewery.jpg]]
*Meshtun (left), Waterkettle (middel, top), Wortkettle (middle, bottom), Fermentation cask (right)*

To protect the DS18B20 thermowells have been used.
[[img/WaterkettleSensor.jpg]]
![Thermowell in waterkettle]()
*Thermowell in the waterkettle*

Of cause also the temperature of the drinkable beer in the keezer is monitored.
[[img/KeezerSensor.jpg]]
*Keezer - Freezer with an IncBird temperature controll*

Heard of the monitoring system is installed in an industrial casing and XLR plugs have been used to connect the sensors to the system.
[[img/PredixBrewPi.jpg]]

# Frontend

While the scope of this project (PredixBrewPi) is to capture sensor data and push it to the Predix Cloud, there is another project (PredixBrewApp) to display the timeseries data.
PredixBrew app is a Single Page Application (SPA), that uses Polymer for the frontend and an Node.js/Express server in the backend (everything included in the Predix WebApp Starter).

The app can show the charts during a brewing process or display the current values and warnings if a tag is not in the expected range.

[[img/verlauf.png]]
*Combined graph of all temperature sensors during the brewing process*

[[img/warnings.png]]
*Most temperatures are not in the expected range as the brewing process has not started*

As alternative to development of a SPA it is also possible to use a low-code approach to display the data from a Predix Timeseries. The graph below was created with Predix Studio that can connect to the same Predix Timeseries service.


[[img/PredixStudio.jpeg]]
*Screenshot from a Predix Studio app - with additional timeline events*
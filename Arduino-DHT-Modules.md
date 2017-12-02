## Arduino + W5100 - DHT Modules
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-Arduino) for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested), Nano, Micro should work
* W5100 shield (tested) or other ethernet module


|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|DHT11|Temperature and Humidity|[Aliexpress](https://www.aliexpress.com/item/1pcs-DHT11-Digital-Temperature-and-Humidity-Sensor-IN-STOCK/917193337.html)|
|DHT22|Temperature and Humidity|[Aliexpress](https://www.aliexpress.com/item/DHT22-digital-temperature-and-humidity-sensor-Temperature-and-humidity-module-AM2302-replace-SHT11-SHT15/32569480068.html)|


Software
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZsensorDHT`

`#include "config_DHT.h"`

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|DHT Module|D8|-|


Vcc pin of the Arduino and the DHT Module to a 5V supply source
Ground pins of the Arduino and the DHT Module to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_DHT.png)


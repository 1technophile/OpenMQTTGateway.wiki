## ESP8266 DHT Modules
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Tested Modules for the DHT Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|DHT11|Temperature and Humidity|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
|DHT22|Temperature and Humidity|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|


### Hardware setup

Connect the following pins:

|Module Pin|NodeMCU / ESP8266 Pin|
|-|:-:|
|DHT Module|D1|

Vcc pin of the ESP8266 and the DHT Module to a 5V supply source
Ground pins of the ESP8266 and the DHT Module to the ground of the supply source.

![Addon_DHT](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_DHT.png)

### Software setup
For the libraries take the version linked into [Lib folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/lib)

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZsensorDHT`

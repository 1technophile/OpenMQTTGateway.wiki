[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## Arduino + W5100 - DHT Modules
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-Arduino) for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested), Nano, Micro should work
* W5100 shield (tested) or other ethernet module


|Module|Purpose|Where to Buy|
|-|-|-|
|DHT11|Temperature and Humidity|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
|DHT22|Temperature and Humidity|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|


Software

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZsensorDHT`

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|DHT Module|D8|-|

Vcc pin of the Arduino and the DHT Module to a 5V supply source
Ground pins of the Arduino and the DHT Module to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_DHT.png)


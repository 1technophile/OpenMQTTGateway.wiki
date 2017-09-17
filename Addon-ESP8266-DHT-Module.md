## Addon ESP8266 DHT Module
### Prerequisites
Note: Gateways can be used separately.

It is required you have allready build the Basic IR Gateway!
If you missed that take a look here on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

### Tested Modules for the DHT Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|DHT11|Temperature and Humidity|[Aliexpress](https://www.aliexpress.com/item/1pcs-DHT11-Digital-Temperature-and-Humidity-Sensor-IN-STOCK/917193337.html)|
|DHT22|Temperature and Humidity|[Aliexpress](https://www.aliexpress.com/item/DHT22-digital-temperature-and-humidity-sensor-Temperature-and-humidity-module-AM2302-replace-SHT11-SHT15/32569480068.html)|


### Hardware setup

Connect the following pins:

|Module Pin|NodeMCU / ESP8266 Pin|
|-|:-:|
|DHT Module|D3|

Vcc pin of the ESP8266 and the DHT Module to a 5V supply source
Ground pins of the ESP8266 and the DHT Module to the ground of the supply source.

![Addon_DHT](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_DHT.png)


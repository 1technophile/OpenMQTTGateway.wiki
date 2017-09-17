## Addon ESP8266 - HM10 Bluetooth Module
### Prerequisites
Note: Gateways can be used separately.

It is required you have allready build the Basic IR Gateway!
If you missed that take a look here on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

### Required Module for this Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|HM 10 Keyes bluetooth module|Bluetooth|[Aliexpress](https://www.banggood.com/fr/KEYES-HM-10-6-Pin-Transparent-BLE-Bluetooth-V4_0-Serial-Port-Module-With-Logic-Level-Translator-p-1023524.html)|


### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|HM10 Bluetooth Module|D6|D7|

Vcc pin of the ESP8266 and the HM10 Module to a 5V supply source
Ground pins of the ESP8266 and the HM10 Module to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_BT.png)

## ESP8266 - HM10 Bluetooth Module
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Required Module for this Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|HM 10 Keyes bluetooth module|Bluetooth|[Banggood](https://www.banggood.com/fr/KEYES-HM-10-6-Pin-Transparent-BLE-Bluetooth-V4_0-Serial-Port-Module-With-Logic-Level-Translator-p-1023524.html)|


### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|HM10 Bluetooth Module|D6|D7|

Vcc pin of the ESP8266 and the HM10 Module to a 5V supply source
Ground pins of the ESP8266 and the HM10 Module to the ground of the supply source.

![Addon_BT](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_BT.png)

### Software setup:

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayBT`

`#include "config_BT.h"`

For your first tests comment the others Zgateway and config files.

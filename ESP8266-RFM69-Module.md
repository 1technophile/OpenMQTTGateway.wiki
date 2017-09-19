## ESP8266 - RFM69 Module
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_ESP8266_mini_RFM69.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations.

### Tested Module for the RFM69 Addon:

|Module|Purpose|Where to Buy (examples)|Additional Library|
|-|-|-|-|
|RFM69|RF Module|-|[LowPowerLab](https://github.com/LowPowerLab/RFM69)|
|Antenna|Antenna (compulsory)|-|-|

### Hardware setup:

|RFM69 Module|NodeMCU / ESP8266|GPIO|
|:-:|:-:|:-:|
|NSS|D1|GPIO05|
|DIO0|D8|GPIO15|
|SCK|D5|GPIO14|
|MOSI|D7|GPIO13|
|MISO|D6|GPIO12|
|GND|GND|-|
|3v3|3v3|-|

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_RFM69.png)

### Software setup

Uncomment the wiring for RFM69

`#define RFM69_Wiring`

`//#define Classic_Wiring`

And comment the others wiring.

in user_config.h

**Remove from the RFM69 library folder the file RFM69_OTA.cpp and RFM69_OTA.h**
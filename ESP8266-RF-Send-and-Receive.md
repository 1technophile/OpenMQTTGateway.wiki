## ESP8266 - RF Send and Receive 
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|XD RF 5V|433Mhz Receiver|-|
|FS1000A|433Mhz Transmitter|-|
* or better alternative superheterodyne STX882 & SRX882

### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|RF Receive Module|D3|-|
|RF Send Module|-|RX|

If the gateway works only when serial monitor is connected don't use D3 use D2 instead (gpio 4) and modify config_RF.h accordingly.

Vcc pin of the ESP8266, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the ESP8266, the RF Emitter and RF Receiver to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_RF.png)

### Software setup:
Prerequisites (take the libraries from the libraries folder of the repo)
* RCSwitch library
* NewRemoteSwitch library (if you need KAKU protocol) https://github.com/1technophile/NewRemoteSwitch
* Pubsubclient library
* Ethernet library
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayRF`

`#include "config_RF.h"`

If you want to use KAKU protocol uncomment also 
`#define ZgatewayRF2`

For your first tests comment the others Zgateway and config files.

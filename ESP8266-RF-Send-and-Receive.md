## ESP8266 - RF Send and Receive 
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy|
|-|-|-|
|SRX882|433Mhz Receiver|[compatible parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
|STX882|433Mhz Transmitter|[compatible parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
* or alternative XD RF 5V& FS1000A 

### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|RF Receive Module data pin|D2 or D3 or D1|-|
|RF Send Module data pin|-|RX|

**If the gateway works only when serial monitor is connected don't use D3 use D2 instead (gpio 4) and modify config_RF.h accordingly.**

**With SRX882 some users reported that D3 is not working use D1 instead in this case and modify config_RF.h accordingly.**

Vcc pin of the ESP8266, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the ESP8266, the RF Emitter and RF Receiver to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_RF.png)

### Software setup:
For the libraries take the version linked into [Libfolder](https://github.com/1technophile/OpenMQTTGateway/tree/master/lib)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayRF`

If you want to use KAKU protocol uncomment also 
`#define ZgatewayRF2`

If you want to use the [protocols](https://manual.pilight.org/protocols/433.92/index.html) supported by Pilight library comment also 
`#define ZgatewayRF2`
`#define ZgatewayRF`
and uncomment
`#define ZgatewayPiLight`

For your first tests comment the others Zgateway.

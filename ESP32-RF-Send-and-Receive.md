## ESP32 - RF Send and Receive
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP32) for a quick overview about all Modules and possible Combinations. 

### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy|
|-|-|-|
|XD RF 5V|433Mhz Receiver|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
|FS1000A|433Mhz Transmitter|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
* or better alternative superheterodyne STX882 & SRX882

### Hardware setup:

|Module Pin| ESP32 RX Pin|ESP32 TX Pin|
|-|:-:|:-:|
|RF Receive Module data pin|27|-|
|RF Send Module data pin|-|12|

Vcc pin of the ESP32, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the ESP32, the RF Emitter and RF Receiver to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP32_Addon_RF.png)

### Software setup:
For the libraries take the version linked into [Lib folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/lib)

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

Notice that ESP32 dev environnement is still moving and should be considered for beta usage and not production usage in my point of view.
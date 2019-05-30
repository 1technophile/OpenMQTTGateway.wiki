## Arduino + W5100 - RF Send and Receive
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-Arduino) for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested)
* W5100 shield (tested) or other ethernet module


### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy|
|-|-|-|
|XD RF 5V|433Mhz Receiver| [parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
|FS1000A|433Mhz Transmitter|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|
* or better alternative superheterodyne STX882 & SRX882


Software
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Lib folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/lib)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayRF`

_(Please be aware that the Arduino UNO will not have enough memory to have ZgatewayRF and ZmqttDiscovery together. For this combination please use the Arduino Mega board.)_

If you want to use KAKU protocol uncomment also 
`#define ZgatewayRF2`

If you want to use the [protocols](https://manual.pilight.org/protocols/433.92/index.html) supported by Pilight library comment also 
`#define ZgatewayRF2`
`#define ZgatewayRF`
and uncomment
`#define ZgatewayPiLight`

For your first tests comment the others Zgateway.

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|RF (433Mhz) Receive Module data pin|D3|-|
|RF (433Mhz) Send Module data pin|-|D4|

For NodeMCU pins are D4 (GPIO2) for receive and RX (GPIO3) for send.

Vcc pin of the Arduino, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the Arduino, the RF Receiver and RF Receiver to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_RF.png)



## ESP8266 - IR Send and Receive
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

#### Hardware
* ESP8266, NodeMCU V1 (tested), NodeMCU V3(tested) or Wemos D1 mini (tested)
* IR Gateway: an infrared diode for emitting
* IR Gateway: a transistor 2N2222
* IR Gateway: a 330 ohms resistor
* IR Gateway: an infrared receiver

### Hardware setup

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|IR Receive Module|D4|-|
|IR Send Module|-|D0|

`Vcc` pin of the ESP8266, the IR Emitter and IR Receiver to a 5V supply source
`Ground` pins of the ESP8266, the Transistor and IR Receiver to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_IR.png)

The IR setup can work with bc547 and a 4x3 LED-Matrix.

#### Software

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayIR`

`#include "config_IR.h"`

For your first tests comment the others Zgateway and config files.


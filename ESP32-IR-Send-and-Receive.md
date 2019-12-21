[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## ESP32 - IR Send and Receive
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP32) for a quick overview about all Modules and possible Combinations. 

#### Hardware
* ESP32 dev board
* IR Gateway: an infrared diode for emitting
* IR Gateway: a transistor 2N2222
* IR Gateway: a 330 ohms resistor (connecting to D0)
* IR Gateway: a 220 ohms resistor (limit current to LED)
* IR Gateway: an infrared receiver

### Hardware setup

|Module Pin|ESP32 RX Pin|ESP32 TX Pin|
|-|:-:|:-:|
|IR Receive Module|27|-|
|IR Send Module|-|14|

The IR setup can work with bc547 and a 4x3 LED-Matrix.

#### Software

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZgatewayIR`

For your first tests comment the others Zgateway.


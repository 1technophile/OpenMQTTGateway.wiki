## Addon ESP8266 - RF Send and Receive
### Prerequisites
Note: Gateways can be used separately.

It is required you have allready build the Basic IR Gateway!
If you missed that take a look here on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|XD RF 5V|433Mhz Receiver|-|
|FS1000A|433Mhz Transmitter|-|
* or alternative superheterodyne STX882 & SRX882

### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|RF Receive Module|RX|-|
|RF Send Module|-|D8|

Vcc pin of the ESP8266, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the ESP8266, the RF Emitter and RF Receiver to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_RF.png)
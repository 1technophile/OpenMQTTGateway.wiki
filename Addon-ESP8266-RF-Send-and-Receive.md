## ESP8266 Addon ESP8266 RF Send and Receive
### Prerequisites
Note: Gateways can be used separately.

It is required you have allready build the Basic IR Gateway!
If you missed that take a look here on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

Required Modules or this Addon:
* RF Gateway: 433Mhz Receiver XD RF 5V and transmitter FS1000A or superheterodyne STX882 & SRX882

Software
* Take a look on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

### Hardware setup

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|RF Receive Module|RX|-|
|RF Send Module|-|D9|

Vcc pin of the ESP8266, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the ESP8266, the RF Emitter and RF Receiver to the ground of the supply source.

![Addon_RF](https://github.com/1technophile/OpenMQTTGateway/blob/master/img_v0.4-beta/OpenMQTTgateway_Addon_RF.png)
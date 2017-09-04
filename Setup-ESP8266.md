## ESP8266
### Prerequisites
Note: Gateways can be used separately.

Hardware
* ESP8266, NodeMCU V1 (tested), NodeMCU V3(tested) or Wemos D1 mini (tested)
* RF Gateway: 433Mhz Receiver XD RF 5V and transmitter FS1000A or superheterodyne STX882 & SRX882
* IR Gateway: an infrared diode for emitting
* IR Gateway: a transistor 2N2222
* IR Gateway: a 330 ohms resistor
* IR Gateway: an infrared receiver
* BT Gateway: an HM 10 Keyes bluetooth module

Software
* RCSwitch library
* IRremote_ESP8266 library
* Pubsubclient library
* ESP8266WiFi library
* Arduino IDE 1.8.1 or higher with board manager esp8266 2.3.0 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

### Hardware setup

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|IR Receive Module|D4|-|
|IR Send Module|-|D5|
|RF (433Mhz) Receive Module|-|D1|
|RF (433Mhz) Send Module|D2|-|
|Bluetooth Module|D6|D7|



Connect data pin:
* IR_RECEIVER_PIN to pin D4
* IR_EMITTER_PIN to pin D5
* RF_EMITTER_PIN to pin D2
* RF_RECEIVER_PIN to pin D1
* HM 10 RX PIN to pin D6
* HM 10 TX PIN to pin D7

Vcc pin of the emitters, the receivers and HM 10 to a 5V supply source
Ground pins of the emitters, the receivers and HM 10 to the ground of the supply source.

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_IR_RF_BT.png)

The IR setup can work with bc547 and a 4x3 LED-Matrix.

### Software setup
Download the code with all the files and put them on a folder named OpenMQTTGateway. Open the file OpenMQTTGateway.ino

Define your mqtt server and network parameters into the USER PARAMETERS section of the file **User_config.h**

`/*-------------DEFINE YOUR MQTT & NETWORK PARAMETERS BELOW----------------*/`

`//MQTT Parameters definition`

`#define mqtt_server "192.168.1.17"`

`#define mqtt_user "your_username" // not compulsory only if your broker needs authentication`

`#define mqtt_password "your_password" // not compulsory only if your broker needs authentication`

`// Update these with values suitable for your network.`

`#ifdef ESP8266 // for nodemcu, weemos and esp8266`

  `#define wifi_ssid "wifi_name"`

  `#define wifi_password "password"`

`#else // for arduino + W5100`

  `const byte mac[] = {  0xDE, 0xED, 0xAB, 0xFE, 0x23, 0x21 }; //W5100 ethernet shield mac adress`

`#endif`

The values below are optional if you want to use these parameters uncomment line 158 of OpenMQTTGateway.ino

`const byte ip[] = { 192, 168, 1, 99 }; // ip adress`

`const byte gateway[] = { 192, 168, 1, 1 }; //ip adress`

`const byte dns[] = { 192, 168, 1, 1 }; //ip adress`

`const byte subnet[] = { 255, 255, 255, 0 }; //ip adress`

Upload the sketch OpenMQTTGateway.ino to your ESP8266 and open the serial monitor with a speed set to 115200.
Launch or verify that you mosquitto broker is up and running

If the connexion to mosquitto is ok you should see on the serial monitor of the arduino IDE "connected" & "subscription OK to home/commands/#"
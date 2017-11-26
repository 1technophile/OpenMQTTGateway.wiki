## Arduino + W5100 - RF Send and Receive
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-Arduino) for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested)
* W5100 shield (tested) or other ethernet module


### Tested Modules for the RF Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|XD RF 5V|433Mhz Receiver|-|
|FS1000A|433Mhz Transmitter|-|
* or better alternative superheterodyne STX882 & SRX882


Software
* RCSwitch library
* NewRemoteSwitch library (if you need KAKU protocol) https://github.com/1technophile/NewRemoteSwitch
* Pubsubclient library
* Ethernet library
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayRF`

`#include "config_RF.h"`

If you want to use KAKU protocol uncomment also 
`#define ZgatewayRF2`

For your first tests comment the others Zgateway and config files.

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|RF (433Mhz) Receive Module|D3|-|
|RF (433Mhz) Send Module|-|D4|


Vcc pin of the Arduino, the RF Emitter and RF Receiver to a 5V supply source
Ground pins of the Arduino, the RF Receiver and RF Receiver to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_RF.png)


## Software setup
Download the code with all the files and put them on a folder named OpenMQTTGateway. Open the file OpenMQTTGateway.ino

**IMPORTANT NOTE: On arduino UNO comment the following line **
**`#define IR_USE_TIMER2`** line 137
**and uncomment `#define IR_USE_TIMER1 `** line 138
**into the library <library>IRremote/boarddefs.h so as to free pin D3 for RF_RECEIVER_PIN**

Define your mqtt server and network parameters into the USER PARAMETERS section of the file **User_config.h**

`/*-------------DEFINE YOUR MQTT & NETWORK PARAMETERS BELOW----------------*/`

`//MQTT Parameters definition`

`#define mqtt_server "**192.168.1.17**"`

`#define mqtt_user "your_username" // not compulsory only if your broker needs authentication`

`#define mqtt_password "your_password" // not compulsory only if your broker needs authentication`

`// Update these with values suitable for your network.`

`#ifdef ESP8266 // for nodemcu, weemos and esp8266`

  `#define wifi_ssid "wifi_name"`

  `#define wifi_password "password"`

`#else // for arduino + W5100`

  `const byte mac[] = {  0xDE, 0xED, 0xAB, 0xFE, 0x23, 0x21 }; //W5100 ethernet shield mac adress`

`#endif`

`const byte ip[] = { 192, 168, 1, 99 }; //ethernet shield ip adress`

The values below are optional if you want to use these parameters uncomment line 172 and comment line 171 of OpenMQTTGateway.ino
`const byte gateway[] = { 192, 168, 1, 1 }; //ip adress`

`const byte dns[] = { 192, 168, 1, 1 }; //ip adress`

`const byte subnet[] = { 255, 255, 255, 0 }; //ip adress`

Upload the sketch OpenMQTTGateway.ino to your Arduino and open the serial monitor with a speed set to **115200**.

Launch or verify that you mosquitto broker is up and running

If the connexion to mosquitto is ok you should see on the serial monitor of the arduino IDE "connected" & "subscription OK to home/commands/#"


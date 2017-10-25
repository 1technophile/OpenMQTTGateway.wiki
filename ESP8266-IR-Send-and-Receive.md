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

#### Software
* RCSwitch library
* IRremote_ESP8266 library
* Pubsubclient library
* ESP8266WiFi library
* Arduino IDE 1.8.1 or higher with board manager esp8266 2.3.0 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayIR`

`#include "config_IR.h"`

For your first tests comment the others Zgateway and config files.


### Hardware setup

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|IR Receive Module|D4|-|
|IR Send Module|-|D0|

`Vcc` pin of the ESP8266, the IR Emitter and IR Receiver to a 5V supply source
`Ground` pins of the ESP8266, the Transistor and IR Receiver to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_IR.png)

The IR setup can work with bc547 and a 4x3 LED-Matrix.

### Software setup
Download the code with all the files and put them on a folder named `OpenMQTTGateway`. Open the file `OpenMQTTGateway.ino`

Define your MQTT server and network parameters into the `USER PARAMETERS` section of the file `User_config.h`.

```arduino
/*-------------DEFINE YOUR MQTT & NETWORK PARAMETERS BELOW----------------*/

//MQTT Parameters definition
#define mqtt_server "192.168.1.17"
#define mqtt_user "your_username" // not compulsory only if your broker needs authentication
#define mqtt_password "your_password" // not compulsory only if your broker needs authentication
// Update these with values suitable for your network.
#ifdef ESP8266 // for nodemcu, weemos and esp8266
#define wifi_ssid "wifi_name"
#define wifi_password "password"
```

The values below are optional if you want to use these parameters uncomment line 158 of `OpenMQTTGateway.ino`.

```arduino
const byte ip[] = { 192, 168, 1, 99 }; // ip adress
const byte gateway[] = { 192, 168, 1, 1 }; //ip adress
const byte dns[] = { 192, 168, 1, 1 }; //ip adress
const byte subnet[] = { 255, 255, 255, 0 }; //ip adress
```

Upload the sketch `OpenMQTTGateway.ino` to your ESP8266 and open the serial monitor with a speed set to `115200`.
Launch or verify that your Mosquitto broker is up and running.

If the connection to Mosquitto is ok you should see on the serial monitor of the Arduino IDE `connected` & `subscription OK to home/commands/#`.


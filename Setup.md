# Setting up the gateway
## Arduino + W5100
### Prerequisites
Hardware
* Arduino UNO (tested), Mega, Nano, Micro should work
* W5100 shield  (tested) or other ethernet module
* 433Mhz Receiver XD RF 5V and transmitter FS1000A 
* an infrared diode for emitting
* a transistor 2N2222
* a 330 ohms resistor
* an infrared receiver

Software
* RCSwitch library
* IRremote library
* Pubsubclient library
* Ethernet library
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)


### Hardware setup
Connect data pin:
IR_RECEIVER_PIN to pin D2
IR_EMITTER_PIN to pin D9
RF_EMITTER_PIN to pin D4
RF_RECEIVER_PIN to pin D3
Vcc pin of the emitters and the receivers to a 5V supply source
Ground pins of the emitters and the receivers to the ground of the supply source.
Software setup
IMPORTANT NOTE: On arduino UNO comment the following line
`````#define IR_USE_TIMER2 `````
and uncomment #define IR_USE_TIMER1 
on library <library>IRremote/IRremoteInt.h so as to free pin D3 for RF_RECEIVER_PIN

Define your mqtt server and network parameters into the USER PARAMETERS section of the file User_config.h
`/*----------------------------USER PARAMETERS-----------------------------*/`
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
  `const byte ip[] = { 192, 168, 1, 99 }; //W5100 ethernet shield ip adress`
`#endif`

Upload the sketch to your ESP8266 and open the serial monitor with a speed set to 115200.
Launch or verify that you mosquitto broker is up and running

If the connexion to mosquitto is ok you should see on the serial monitor of the arduino IDE "connected" & "subscription OK to home/commands/#"

## ESP8266
### Prerequisites
Hardware
* ESP8266, NodeMCU V1 (tested), NodeMCU V3(tested)
* 433Mhz Receiver XD RF 5V and transmitter FS1000A 
* an infrared diode for emitting
* a transistor 2N2222
* a 330 ohms resistor
* an infrared receiver
Software
* RCSwitch library
* IRremote_ESP8266 library
* Pubsubclient library
* ESP8266WiFi library
* Arduino IDE 1.8.1 or higher with doard manager esp8266 2.3.0 or higher
* An MQTT broker (like mosquitto)

### Hardware setup
Connect data pin:
IR_RECEIVER_PIN to pin D4
IR_EMITTER_PIN to pin D5
RF_EMITTER_PIN to pin D2
RF_RECEIVER_PIN to pin D1
Vcc pin of the emitters and the receivers to a 5V supply source
Ground pins of the emitters and the receivers to the ground of the supply source.
Software setup
Define your mqtt server and network parameters into the USER PARAMETERS section of the file User_config.h
`/*----------------------------USER PARAMETERS-----------------------------*/`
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
  `const byte ip[] = { 192, 168, 1, 99 }; //W5100 ethernet shield ip adress`
`#endif`

Upload the sketch to your ESP8266 and open the serial monitor with a speed set to 115200.
Launch or verify that you mosquitto broker is up and running

If the connexion to mosquitto is ok you should see on the serial monitor of the arduino IDE "connected" & "subscription OK to home/commands/#"
Gateway user guide
RF gateway
Send data by MQTT to convert it on RF signal 
    mosquitto_pub -t home/commands/MQTTto433 -m 1315156

Arduino IDE serial data received when publishing data by MQTT



We see that the Arduino receive the value 1315156 on the MQTT subject "MQTTto433" and send the data by RF

Arduino IDE serial data received when receiving data by 433Mhz

MQTT subject follow from command line:
    sudo mosquitto_sub -t home/# -v
home/433toMQTT 1312084 
home/433toMQTT 1312095

For RF if you want to use a different RCswitch protocol put inside your topic 433_2, 2 representing the protocol you want to use.
For RF if you want to use a pulselength 315 put inside your topic PLSL_315
Example:
mosquitto_pub -t home/commands/PLSL_315/433_4 -m 1315156
will make RCswitch use the protocol 4 with a pulselength of 315ms
RF supported protocols
433_1
433_2
433_3
433_4
433_5
433_6

If you don’t want to use special parameters for RF just publish your data into “home/commands/MQTTto433”


## ## ## IR gateway
If you already subscribed to 
    mosquitto_sub -t home/# -v
And press your IR remote control in front of the receiver led you should see the following message for example:

home/sensors/ir 3609272523

You can take this code and try to reproduce it with the gateway. With the IR gateway you need to put on the topic the protocol you want to use to send the signal, the different protocols implemented are the following, the MQTT keyword to include is between "":
“IR_G"
“IR_Sony"
“IR_COOLIX"
“IR_Whynter"
“IR_NEC"
“IR_DISH"
“IR_Sharp"
“IR_SAMSUNG"

For example if I want to send a command to a sony TV you can use the following command:

`````mosquitto_pub -t home/commands/IR_Sony -m 3609272523`````

The code after the -m represent the value you want to send.

If you don’t want to use special parameters for IR just publish your data into “home/commands/MQTTtoIR”




## Quick Overview: Arduino Modules
### Possible Module Combinations with Arduino
These combinations are suggestions made from a work of @hannesdi and @1technophile you can of course change the pinout and combination according to your needs.

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)
and the compatible parts [here](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)

Define the pins you want to use for your gateways into each 'config_XX.h`. Example so as to define the pin of your RF receiver and transmitter if you don't use the ones per defaults go to config_RF.h

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/Arduino-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/Arduino-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/Arduino-BT-Module)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)](../wiki/Arduino-DHT-Modules)

**Arduino + IR + RF + BT + DHT**


## Software setup
1. Download the code with all the files and put them on a folder named `OpenMQTTGateway`
1. Copy OpenMQTTGateway/lib to "sketchbook folder"/libraries
1. Open the file `OpenMQTTGateway.ino`

**IMPORTANT NOTE: On arduino UNO comment the following line **
**`#define IR_USE_TIMER2`** line 137
**and uncomment `#define IR_USE_TIMER1 `** line 138
**into the library <library>IRremote/boarddefs.h so as to free pin D3 for RF_RECEIVER_PIN and assign IR Led emitter to D9**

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

Once the setup is done you can now go to the gateways/sensors you want to setup:

>>[IR Send and Receive](../wiki/Arduino-IR-Send-and-Receive)

>>[RF Send and Receive](../wiki/Arduino-RF-Send-and-Receive)

>>[Bluetooth LE Module](../wiki/Arduino-BT-Module) 

>>[DHT Modules](../wiki/Arduino-DHT-Modules) 

>>[PIR Modules](../wiki/PIR-Modules) 

>>[All in One Gateway IR+RF+BT+DHT](../wiki/Arduino-AllInOne)

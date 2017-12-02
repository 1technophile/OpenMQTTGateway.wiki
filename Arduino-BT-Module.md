## Arduino + W5100 - HM10 Bluetooth Module
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-Arduino) for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested)
* W5100 shield (tested) or other ethernet module


### Tested Modules for the BT Addon:

|Module|Purpose|Where to Buy (examples)|
|-|-|-|
|HM 10 Keyes bluetooth module|Bluetooth|[Banggood](https://www.banggood.com/fr/KEYES-HM-10-6-Pin-Transparent-BLE-Bluetooth-V4_0-Serial-Port-Module-With-Logic-Level-Translator-p-1023524.html)|


Software
* Pubsubclient library
* Ethernet library
* Arduino IDE 1.8.1 or higher with board manager Arduino AVR boards 1.6.17 or higher
* An MQTT broker (like mosquitto)

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayBT`

`#include "config_BT.h"`

For your first tests comment the others Zgateway and config files.

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|HM10 Bluetooth Module|D6|D5|


Vcc pin of the Arduino and the HM10 Module to a 5V supply source
Ground pins of the Arduino and the HM10 Module to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_BT.png)


## Software setup
Download the code with all the files and put them on a folder named OpenMQTTGateway. Open the file OpenMQTTGateway.ino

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

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
`#define TimeBtw_Read 10000 //define the time between 2 scans`

If you HM10/11 firmware version is below V601 comment the line below
`#define ZgatewayBT_v6xx // comment if you don't have a firmware version of HM10/11 >= v601`

Upload the sketch OpenMQTTGateway.ino to your Arduino and open the serial monitor with a speed set to **115200**.

Launch or verify that you mosquitto broker is up and running

If the connexion to mosquitto is ok you should see on the serial monitor of the arduino IDE "connected" & "subscription OK to home/commands/#"

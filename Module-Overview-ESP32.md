## Quick Overview: ESP32 Modules
WARNING: ESP32 Arduino ENV is currently in development, I will not consider using ESP32 for a production use. The known limitations are:
* wifi doesn't reconnect automaticaly ( a workaround has been implemented)
* the size of BLE library is too big for some boards (you can apply [these instructions](https://github.com/nkolban/esp32-snippets/issues/441) to avoid that)
* the BLE stack sometimes stop responding and scanning (and need an ESP restart)

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP32-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/ESP32-BT-Module)

***
### Software setup

Download the Arduino ESP32 environment corresponding to the version below (latest versions are too heavy)
https://github.com/espressif/arduino-esp32/archive/a153f6ad280e5932be9c80341556348ff505d586.zip 
or the latest version and apply [these instructions](https://github.com/nkolban/esp32-snippets/issues/441), 
install it following the Instructions below (skip the step on which you get the latest version as you already downloaded the good one):

[**For windows**](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/windows.md).

[**For Ubuntu**](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/debian_ubuntu.md)

In short:
* extract the folder into /Arduino/Hardware
* Rename the folder arduino-esp32
* Then cd to /Arduino/hardware/arduino-esp32/tools
* and run: sudo python get.py(linux) or get.exe (windows)

Download the OpenMQTTGateway code with all the files and put them on a folder named `OpenMQTTGateway`. Open the file `OpenMQTTGateway.ino`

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

If the connection to Mosquitto is ok you should see on the serial monitor of the Arduino IDE `connected` & `subscription OK`.

Notice that ESP32 dev environnement is still moving and **should be considered for beta usage and not production usage** in my point of view.

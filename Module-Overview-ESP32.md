## Quick Overview: ESP32 Modules
WARNING: ESP32 Arduino ENV is currently in development, I will not consider using ESP32 for a production use.

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)

Define the pins you want to use for your gateways into each 'config_XX.h`. Example so as to define the pin of your RF receiver and transmitter if you don't use the ones per defaults go to config_RF.h

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP32-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/ESP32-BT-Module)

***
### Software setup
1. Install Arduino IDE if you don't have
1. Uninstall your previous arduino esp32 version (remove folders) if you have
1. Follow [these instructions](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md) so as to install ESP32 board
1. **Delete the BLE folder from this folder C:\Users\\(username)\AppData\Local\Arduino15\packages\esp32\hardware\esp32\1.0.2\libraries**, if you don't do this you will not be able to compile
1. Download the OpenMQTTGateway code with all the files and put them on a folder named `OpenMQTTGateway`.
1. Copy OpenMQTTGateway/lib to "sketchbook folder"/libraries
1. Open the file `OpenMQTTGateway.ino`
1. choose board ESP32 dev module or the name of your board (if existing in the list)
1. change partition scheme to minimal SPIFFS (if you don't do that you will not have enough space for your program), if your board is not caompatible with ESP32 dev module choice you can modify [parameters manualy](https://github.com/1technophile/OpenMQTTGateway/wiki/Sketch-too-big,-instructions-to-avoid-this-error-with-BLE-library-(if-not-using-minimal-SPIFFS))

1.Define your MQTT server and network parameters into the `USER PARAMETERS` section of the file `User_config.h`.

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

Choose now the gateway you want to use with your ESP32 by following the guides below

>>[RF Send and Receive](../wiki/ESP32-RF-Send-and-Receive)

>>[Bluetooth LE](../wiki/ESP32-BT-Module) 

>>[LORA](../wiki/ESP32-LORA-Module) 

Upload the sketch `OpenMQTTGateway.ino` to your ESP32 and open the serial monitor with a speed set to `115200`.
Launch or verify that your Mosquitto broker is up and running.

If the connection to Mosquitto is ok you should see on the serial monitor of the Arduino IDE `connected` & `subscription OK`.

Once the setup is done you can now go to the gateways/sensors you want to setup:

>>[RF Send and Receive](../wiki/ESP32-RF-Send-and-Receive)

>>[Bluetooth LE](../wiki/ESP32-BT-Module) 

>>[LORA](../wiki/ESP32-LORA-Module) 
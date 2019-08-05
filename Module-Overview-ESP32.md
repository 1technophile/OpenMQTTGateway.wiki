## Quick Overview: ESP32 Modules
WARNING: ESP32 Arduino ENV is currently in development, I will not consider using ESP32 for a production use.

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)

Define the pins you want to use for your gateways into each 'config_XX.h`. Example so as to define the pin of your RF receiver and transmitter if you don't use the ones per defaults go to config_RF.h

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP32-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/ESP32-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/ESP32-BT-Module)

***

### Software setup
Upload the program with [platformio](https://platformio.org/install/ide?install=vscode), you can use the white arrow of the bottom blue bar.

**The default password for wifi manager is "your_password"**

#### With wifi manager portal upload the code to your ESP32, search for your device by wifi and connect to it,
* Select your wifi
* Set your wifi password
* Set your MQTT Server IP
* Set your MQTT Server username (not compulsory)
* Set your MQTT Server password (not compulsory)

The ESP restart and connect to your network. Note that your credentials are saved into the ESP memory, if you want to redo the configuration you have to erase the ESP memory by using:
`platformio run --target erase`

You can also use the manual setup below

#### With manual setup define your MQTT server and network parameters into this section of the file `User_config.h`.

```
/*-------------DEFINE YOUR MQTT & NETWORK PARAMETERS BELOW----------------*/

//MQTT Parameters definition
#define mqtt_server "192.168.1.17"
#define mqtt_user "your_username" // not compulsory only if your broker needs authentication
#define mqtt_password "your_password" // not compulsory only if your broker needs authentication
// Update these with values suitable for your network.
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
Upload the program with [platformio](https://platformio.org/install/ide?install=vscode), you can use the white arrow of the bottom blue bar.

If the connection to Mosquitto is ok you should see on the serial monitor `connected` & `subscription OK`.

On your broker you should see:
`home/OpenMQTTGateway/LWT Online`
`home/OpenMQTTGateway/version`

Choose now the gateway you want to use with your ESP32 by following the guides below

>>[RF Send and Receive](../wiki/ESP32-RF-Send-and-Receive)

>>[IR Send and Receive](../wiki/ESP32-IR-Send-and-Receive)

>>[Bluetooth LE](../wiki/ESP32-BT-Module) 

>>[LORA](../wiki/ESP32-LORA-Module) 

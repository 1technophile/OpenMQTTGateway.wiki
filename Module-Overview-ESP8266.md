## Quick Overview: ESP8266 Modules
### Usable Modules with ESP8266

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)
The compatible pins can be found [here](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1864843263) and the compatible parts [here](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)

Define the pins you want to use for your gateways into each 'config_XX.h`. Example so as to define the pin of your RF receiver and transmitter if you don't use the ones per defaults go to config_RF.h

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/ESP8266-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP8266-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/ESP8266-BT-Module)

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)](../wiki/ESP8266-DHT-Modules)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_I2C.png)](../wiki/ESP8266-I2C-Modules)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RFM69.png)](../wiki/ESP8266-RFM69-Module)


***



### Possible Module Combinations with ESP8266
These combinations are suggestions made from a work of @hannesdi and @1technophile you can of course change the pinout and combination according to your needs.

**Setup 1** (Most Features in one Setup):

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/ESP8266-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP8266-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/ESP8266-BT-Module)

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_I2C.png)](../wiki/ESP8266-I2C-Modules)

**ESP8266 + IR + RF + BT + I2C**

***

**Setup 2** (Limited Modules cause the RFM69 uses more specific Pins)

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/ESP8266-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/ESP8266-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RFM69.png)](../wiki/ESP8266-RFM69-Module)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)](../wiki/ESP8266-DHT-Modules)

**ESP8266 + IR + RF + RFM69 + DHT**

### Software setup
1. Install Arduino IDE 
1. From Arduino IDE board manager install ESP8266 version 2.4.2 (2.5.0 beta is not working yet)
1. Download the code with all the files and put them on a folder named `OpenMQTTGateway`
1. Copy OpenMQTTGateway/lib to "sketchbook folder"/libraries
1. Open the file `OpenMQTTGateway.ino`

If you want to use wifi manager web portal change WifiManager_password into user_config.h by a password of your choice. If you don't want to use wifi manager portal just uncomment the line below:
`#define ESPWifiManualSetup true ` and go to section [below](../wiki/Module-Overview-ESP8266#with-manual-setup-define-your-mqtt-server-and-network-parameters-into-this-section-of-the-file-user_configh)

**The default password for wifi manager is "your_password"**

#### With wifi manager portal upload the code to your ESP8266, search for your device by wifi and connect to it,
* Select your wifi
* Set your wifi password
* Set your MQTT Server IP
* Set your MQTT Server username (not compulsory)
* Set your MQTT Server password (not compulsory)

The ESP restart and connect to your network. Note that your credentials are saved into the ESP memory, if you want to redo the configuration with the web portal uncomment temporary 
`SPIFFS.format();`
from OpenMQTTGateway.ino

#### With manual setup define your MQTT server and network parameters into this section of the file `User_config.h`.

```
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

On your broker you should see:
`home/OpenMQTTGateway/LWT Online`
`home/OpenMQTTGateway/version`

Once the setup is done you can now go to the gateways/sensors you want to setup:

>>[IR Send and Receive](../wiki/ESP8266-IR-Send-and-Receive)

>>[RF Send and Receive](../wiki/ESP8266-RF-Send-and-Receive)

>>[I2C-Bus Modules](../wiki/ESP8266-I2C-Modules)

>>[Bluetooth LE Module](../wiki/ESP8266-BT-Module) 

>>[DHT Modules](../wiki/ESP8266-DHT-Modules) 

>>[RFM69 Gateway](../wiki/ESP8266-RFM69-Module)

>>[2G Gateway (GSM/GPRS)](../wiki/GSM-GPRS---2G-gateway)

>>[PIR Modules](../wiki/PIR-Modules) 
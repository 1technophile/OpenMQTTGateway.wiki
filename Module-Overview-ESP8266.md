[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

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

Once the setup is done you can now go to the gateways/sensors you want to setup:

>>[IR Send and Receive](../wiki/ESP8266-IR-Send-and-Receive)

>>[RF Send and Receive](../wiki/ESP8266-RF-Send-and-Receive)

>>[I2C-Bus Modules](../wiki/ESP8266-I2C-Modules)

>>[Bluetooth LE Module](../wiki/ESP8266-BT-Module) 

>>[DHT Modules](../wiki/ESP8266-DHT-Modules) 

>>[RFM69 Gateway](../wiki/ESP8266-RFM69-Module)

>>[2G Gateway (GSM/GPRS)](../wiki/GSM-GPRS---2G-gateway)

>>[PIR Modules](../wiki/PIR-Modules) 
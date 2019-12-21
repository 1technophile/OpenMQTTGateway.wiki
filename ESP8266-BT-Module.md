[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## ESP8266 - HM10 Bluetooth Module
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Required Module for this Addon:

|Module|Purpose|Where to Buy|
|-|-|-|
|HM 10 Keyes bluetooth module|Bluetooth|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|


### Hardware setup:

|Module Pin|NodeMCU / ESP8266 RX Pin|NodeMCU / ESP8266 TX Pin|
|-|:-:|:-:|
|HM10 Bluetooth Module|D6|D7|

Vcc pin of the ESP8266 and the HM10 Module to a 5V supply source
Ground pins of the ESP8266 and the HM10 Module to the ground of the supply source.

![Addon_BT](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_BT.png)

### Software setup:

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZgatewayBT`

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
`#define TimeBtw_Read 10000 //define the time between 2 scans`

The HM10/11 firmware version must be >= v601`

For your first tests comment the others Zgateway and config files.

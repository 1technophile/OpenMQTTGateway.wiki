[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## ESP32 - Bluetooth

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP32) for a quick overview about all Modules and possible Combinations. 

### Required Module for this Addon:
No required module, bluetooth is integrated into the ESP32 chip!

### Software setup:

#### If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZgatewayBT`

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
`#define TimeBtw_Read 55555 //define the time between 2 scans`

You can later on set this time by an mqtt command or fire it on command.


## ESP32 - Bluetooth

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP32) for a quick overview about all Modules and possible Combinations. 

### Required Module for this Addon:
No required module, bluetooth is integrated into the ESP32 chip!

### Software setup:
#### For the libraries take the version linked below:
https://github.com/1technophile/OpenMQTTGateway/tree/master/lib/ESP32_BLE_Arduino

#### If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayBT`

`#include "config_BT.h"`

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
`#define TimeBtw_Read 10000 //define the time between 2 scans`

For your first tests comment the others Zgateway and config files.

Notice that ESP32 dev environnement is still moving and should be considered for beta usage and not production usage in my point of view.

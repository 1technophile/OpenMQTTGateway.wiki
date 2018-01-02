## ESP32 - Bluetooth

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP32) for a quick overview about all Modules and possible Combinations. 

### Required Module for this Addon:
No required module, bluetooth is integrated into the ESP32 chip!

### Software setup:
#### For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

If you want to read mi flora data You will need to overwrite two files into the ESP32_BLE_Arduino folder "src"

Download:
https://raw.githubusercontent.com/nkolban/esp32-snippets/master/cpp_utils/BLEAdvertisedDevice.h

and

https://raw.githubusercontent.com/nkolban/esp32-snippets/master/cpp_utils/BLEAdvertisedDevice.cpp

And place them into \libraries\ESP32_BLE_Arduino\src

#### If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayBT`

`#include "config_BT.h"`

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
`#define TimeBtw_Read 10000 //define the time between 2 scans`

For your first tests comment the others Zgateway and config files.

Notice that ESP32 dev environnement is still moving and should be considered for beta usage and not production usage in my point of view.

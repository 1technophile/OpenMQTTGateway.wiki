[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## Arduino + W5100 - HM10 Bluetooth Module
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [[Link|Module-Overview-Arduino]] for a quick overview about all Modules and possible Combinations. 

Hardware
* Arduino UNO (tested), Mega (tested), Duelmilanove Atmega328(tested)
* W5100 shield (tested) or other ethernet module


### Tested Modules for the BT Addon:

|Module|Purpose|Where to Buy|
|-|-|-|
|HM 10 Keyes bluetooth module|Bluetooth|[parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|


Software

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

```C++
#define ZgatewayBT
```

For your first tests comment the others Zgateway.

### Hardware setup:

|Module Pin|Arduino RX Pin|Arduino TX Pin|
|-|:-:|:-:|
|HM10 Bluetooth Module|D6|D5|


Vcc pin of the Arduino and the HM10 Module to a 5V supply source
Ground pins of the Arduino and the HM10 Module to the ground of the supply source.

![IR](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_Arduino_Addon_BT.png)


## Software setup

Set the BLE gateway parameters in config_BT.h

Define the time you want between Bluetooth beacons/Mi flora scans in ms:
```C++
#define TimeBtw_Read 10000 //define the time between 2 scans
```

The HM10/11 firmware version must be  >= v601

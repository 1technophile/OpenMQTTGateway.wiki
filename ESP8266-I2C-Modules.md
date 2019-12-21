[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## ESP8266 I2C-Bus Modules
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_I2C.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations.

### Tested Modules for the I2C-Bus Addon:

|Module|Purpose|Where to Buy|Additional Library|
|-|-|-|-|
|BME280|Temperature, Humidity and Pressure| [parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|[SparkFun BME280 library](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)|
|BH1750|Light / Ambience| [parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)|

### Hardware setup

Connect the following pins:

|I2C Module|NodeMCU / ESP8266|
|:-:|:-:|
|Vcc|Vu (5V)|
|GND|GND|
|SCL|D1|
|SDA|D2|
|ADD|N/C (Not Connected)|

Before connecting the Power Pins check the voltage that your sensor can accept (5V or 3,3V) and connect it to the corresponding power supply pin


![Addon_I2C-Bus](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_I2C.png)

### Software setup
If you want to use theses sensors uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZsensorBH1750`

`#define ZsensorBME280`

## ESP8266 I2C-Bus Modules
![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_I2C.png)

### Prerequisites
Note: Gateways can be used separately. Follow this [Link](../wiki/Module-Overview-ESP8266) for a quick overview about all Modules and possible Combinations. 

### Tested Modules for the I2C-Bus Addon:

|Module|Purpose|Where to Buy (examples)|Additional Library|
|-|-|-|-|
|BME280|Temperature, Humidity and Pressure|[Aliexpress](https://https://www.aliexpress.com/item/Breakout-Temperature-Humidity-Barometric-Pressure-BME280-Digital-Sensor-Module/32661117200.html), [Adafruit](https://www.adafruit.com/product/2652), [Sparkfun](https://www.sparkfun.com/products/13676)|[SparkFun BME280 library](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)|
|BH1750|Light / Ambience|[Aliexpress](https://www.aliexpress.com/item/Free-Shipping-GY-302-BH1750-BH1750FVI-light-intensity-illumination-module-3V-5V-We-are-the-manufacturer/32573965506.html)|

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
If you want to use theses sensors uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZsensorBH1750`

`#include "config_BH1750.h"`

`#define ZsensorBME280`

`#include "config_BME280.h"`
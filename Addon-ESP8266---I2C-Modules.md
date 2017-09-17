## Addon ESP8266 I2C-Bus Modules
### Prerequisites
Note: Gateways can be used separately.

It is required you have allready build the Basic IR Gateway!
If you missed that take a look here on the [Main Module](../wiki/ESP8266-Basic-IR-Wiring)

Tested Modules for the I2C-Bus Addon:

|Module|Purpose|Where to Buy (examples)|Additional Library|
|-|-|-|-|
|BME280|Temperature, Humidity and Pressure|[Aliexpress](https://https://www.aliexpress.com/item/Breakout-Temperature-Humidity-Barometric-Pressure-BME280-Digital-Sensor-Module/32661117200.html), [Adafruit](https://www.adafruit.com/product/2652), [Sparkfun](https://www.sparkfun.com/products/13676)|[SparkFun BME280 library](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)|
|BH1750|Light / Ambience|[Aliexpress](https://www.aliexpress.com/item/Free-Shipping-GY-302-BH1750-BH1750FVI-light-intensity-illumination-module-3V-5V-We-are-the-manufacturer/32573965506.html)|


### Hardware setup

Connect the following pins:

|I2C Module|NodeMCU / ESP8266|Arduino Uno|
|:-:|:-:|:-:|
|Vcc|Vu (5V)|5V|
|GND|GND|GND|
|SCL|D1|A5|
|SDA|D2|A4|
|ADD|N/C (Not Connected)|N/C (Not Connected)|

Before connecting the Power Pins check the voltage that your sensor can accept (5V or 3,3V) and connect it to the corresponding power supply pin


![Addon_I2C-Bus](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_ESP8266_Addon_I2C.png)


### Software setup

Uncomment the wiring for I2C wiring and comment the other wiring

`#define I2C_Wiring`

`//#define Classic_Wiring`

in user_config.h
## ESP8266
### Prerequisites

If you previously setup your gateway following this [schema](https://github.com/1technophile/OpenMQTTGateway/wiki/Setup-ESP8266) you need to modify your wiring following the schema below


Supported Hardware Modules

|I2C Module Model|What is it for?|Where to get (examples)|Additional Library|
|-|-|-|-|
|BME280|Measuring Temperature, Humidity and Pressure|[Aliexpress](https://https://www.aliexpress.com/item/Breakout-Temperature-Humidity-Barometric-Pressure-BME280-Digital-Sensor-Module/32661117200.html), [Adafruit](https://www.adafruit.com/product/2652), [Sparkfun](https://www.sparkfun.com/products/13676)|[SparkFun BME280 library](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)|
|BH1750|Measuring Light / Ambience|[Aliexpress](https://www.aliexpress.com/item/Free-Shipping-GY-302-BH1750-BH1750FVI-light-intensity-illumination-module-3V-5V-We-are-the-manufacturer/32573965506.html)|


For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

### Hardware setup
Connect the following pins:

|I2C Module|Arduino Uno|ESP8266|
|:-:|:-:|:-:|
|Vcc|5V|Vu (5V)|
|GND|GND|GND|
|SCL|Pin A5|D1|
|SDA|Pin A4|D2|
|ADD|N/C (Not Connected)|N/C (Not Connected)|


Before connecting check the voltage that your sensor can accept (5V or 3,3V) and connect it to the corresponding power supply pin

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_Arduino_IR_RF_I2C.png)


### Software setup

Uncomment the wiring for I2C wiring and comment the other wiring

`#define I2C_Wiring`

`//#define Classic_Wiring`

in user_config.h
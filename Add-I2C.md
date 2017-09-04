## ESP8266
### Prerequisites

If you previously setup your gateway following this [schema](https://github.com/1technophile/OpenMQTTGateway/wiki/Setup-ESP8266) you need to modify your wiring following the schema below


Supported Hardware Modules
* BME280 module for Measuring Temperature, Humidity and Pressure
* BH1750 module for Measuring Light / Ambience
* antenna


Additional Software
* SparkFunBME280 library

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

### Hardware setup
Connect the following pins:

`I2C Module -----> Arduino Uno ----------> ESP8266`
`=================================================`

`Vcc ------------> 5V -------------------> Vu (5V)`

`GND ------------> GND ------------------> GND`

`SCL ------------> Pin A5 ---------------> D1`

`SDA ------------> Pin A4 ---------------> D2`

`ADD ------------> N/C (Not Connected) --> N/C (Not Connected)`


Before connecting check the voltage that your sensor can accept (5V or 3,3V) and connect it to the corresponding power supply pin

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_Arduino_IR_RF_I2C.png)


### Software setup

Uncomment the wiring for I2C wiring and comment the other wiring

`#define I2C_Wiring`

`//#define Classic_Wiring`

in user_config.h
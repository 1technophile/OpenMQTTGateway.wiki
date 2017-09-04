## ESP8266
### Prerequisites

If you previously setup your gateway following this [schema](https://github.com/1technophile/OpenMQTTGateway/wiki/Setup-ESP8266) you need to modify your wiring following the schema below

Hardware
* RFM69 module
* antenna (compulsory)

Software
* RFM69 library

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

### Hardware setup

|RFM69 Module|NodeMCU / ESP8266|GPIO|
|:-:|:-:|:-:|
|NSS|D1|GPIO5|
|DIO0|D8|GPIO15|
|SCK|D5|GPIO14|
|MOSI|D7|GPIO13|
|MISO|D6|GPIO12|
|GND|GND|-|
|3v3|3v3|-|


Connect the following pinspin:
* RFM69_NSS      D1   // GPIO5
* RFM69_DIO0     D8   // GPIO15
* RFM69_SCK      D5   // GPIO14
* RFM69_MOSI     D7   // GPIO13
* RFM69_MISO     D6   // GPIO12

3v3 pin to 3v3 supply and ground to the ground ...

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_IR_RF_RFM69.png)


### Software setup

Uncomment the wiring for RFM69

`#define RFM69_Wiring`

`//#define Classic_Wiring`

And comment the others wiring.

in user_config.h

**Remove from the RFM69 library folder the file RFM69_OTA.cpp and RFM69_OTA.h**
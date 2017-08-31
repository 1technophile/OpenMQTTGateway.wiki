## ESP8266
### Prerequisites
Note: Gateways can be used separately.

Hardware
* RFM69 module
* antenna

Software
* RFM69 library

For the libraries take the version linked into [Libraries folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/libraries)

### Hardware setup
Connect the following pinspin:
* RFM69_NSS      D1   // GPIO5/HCS/D1
* RFM69_DIO0     D8   // GPIO15/D8
* RFM69_SCK      D5   // GPIO14
* RFM69_MOSI     D7   // GPIO13
* RFM69_MISO     D6   // GPIO12

3v3 pin to 3v3 supply and ground to the ground ...

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_IR_RF_RFM69.png)

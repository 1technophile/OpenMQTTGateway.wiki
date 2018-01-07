## SONOFF RF BRIDGE - RF Send and Receive 

### Prerequisites
A sonoff RF Bridge
An FTDI adapter
### Hardware setup:

* Open the Sonoff RF Bridge by inserting a knife between the top plate and the box
* solder if needed 4 pins to the plate at the ESP8285 location
* connect an FTDI adapter (RX to TX and TX to RX, gnd to gnd, 3,3v to 3,3v) to the sonoff rf bridge
* press the reset button on the side of the Sonoff RF Bridge meanwhile connect the ftdi to your PC usb port
* release after 5 seconds the reset button
* put the little switch inside the esp to OFF (this will free the serial port for the firmware upload)

### Software setup:

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewaySRFB`

`#include "config_SRFB.h"`

All the others gateway/sensors must be commented 

And upload the OpenMQTTGateway to the sonoff RF Bridge

Your Arduino IDE must have the following parameters (OTA will appear after the first load with FTDI):

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_SONOFF_RFBRIDGE_Upload_Parameters.png)

Click on upload

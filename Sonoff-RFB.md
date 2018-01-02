## SONOFF RF BRIDGE - RF Send and Receive 

### Prerequisites
A sonoff RF Bridge

### Hardware setup:

No hardware modifications needed

### Software setup:

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewaySRFB`

`#include "config_SRFB.h"`

All the others gateway/sensors must be commented 

And upload the OpenMQTTGateway to the sonoff RF Bridge (FTDI needed the first time connected directly to the RF Bridge)

Your Arduino IDE must have the following parameters (OTA will appear after the first load with FTDI):

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTgateway_SONOFF_RFBRIDGE_Upload_Parameters.png)

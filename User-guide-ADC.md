## Hardware
Any type of sensor with an analogue output can be used. Note that the Esp8266 only has one analogue input, A0. On NodeMCU this is D3 GPIO0.

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZsensorADC`

`#include "config_ADC.h"`
  
To change the Mqtt-topic change home/ADCtoMQTT in [config_ADC.h](https://github.com/1technophile/OpenMQTTGateway/blob/master/config_ADC.h):

`#define ADC   "home/ADCtoMQTT"`
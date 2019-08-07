The code is currently configured to work with RF only or IR only by just plugging the hardware components you need. You can also compile the code corresponding to your usage by following the instructions below:

## With RF only

Into the [User_config.h](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) file comment the other #define Zgateway and keep ZgatewayRF uncommented
```C++
#define ZgatewayRF
//#define ZgatewayIR
```

## With IR only

Into the user_config.h file comment the other #define Zgateway and keep ZgatewayIR uncommented
```C++
//#define ZgatewayRF
#define ZgatewayIR
```
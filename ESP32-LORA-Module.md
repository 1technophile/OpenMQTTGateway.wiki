## ESP32 - LORA Send and Receive

### Prerequisites
An ESP32 board with a LORA module.
Idealy a TTGO board with LORA module included [see parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)

### Software setup:
For the libraries take the version linked into [Lib folder](https://github.com/1technophile/OpenMQTTGateway/tree/master/lib)

And copy the libraries into you sketchbook folder (sketchbook is defined into your arduino IDE preferences)

If you want to use this gateway uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/User_config.h) 

`#define ZgatewayLORA`

For your first tests comment the others Zgateway.

Notice that ESP32 dev environnement is still moving and should be considered for beta usage and not production usage in my point of view.
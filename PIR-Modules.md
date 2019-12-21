[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## Hardware
A HC-SR501 or a HC-SR505 can be used for motion detection. 

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZsensorHCSR501`

Or if you use platformio add it into your `platformio.ini`  section `build_flags` of your environment:

```  '-DZsensorHCSR501="HCSR501"'```

### Hardware setup:
|Module Pin|RX Pin|TX Pin|
|-|:-:|:-:|
|PIR Sensor Out|D7|-|

For Esp32 use D5 instead. This is configured in [config_HCSR501.h](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/config_HCSR501.h). 

Vcc pin of the Arduino/Esp and the PIR to a 5V supply source

Ground pins of the Arduino/Esp and the PIR to the ground of the supply source.

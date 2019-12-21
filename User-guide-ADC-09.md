[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## Hardware
Any type of sensor with an analogue output can be used. Note that the Esp8266 only has one analogue input, A0. On NodeMCU this is D3 GPIO0.
Example usage: Connect an IR-transistor between 3V3 and A0, then a resistor (470k) between A0 and Gnd. The gateway will then send a value that depends on the light level in the room.

If you want to use this sensor uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

```C++
#define ZsensorADC
```

Or if you use platformio add it into your `platformio.ini`  section `build_flags` of your environment:

```INI
  '-DZsensorADC="ADC"'
```

The value is between 0 and 1024 and is tranmitted via Mqtt when it changes. 

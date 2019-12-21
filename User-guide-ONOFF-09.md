[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

This module enables to actuate things by giving to a PIN a HIGH or LOW value corresponding to an MQTT topic.
Example usage: Connect a transistor to power a relay, connect a led...

If you want to use this actuator uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZactuatorONOFF`

The pin controlled is set on config_ONOFF.h
`#define ACTUATOR_ONOFF_PIN 4`

So as to pilot the pin use the following commands:

OFF command:
`mosquitto_pub -t home/OpenMQTTGateway_MEGA/commands/MQTTtoONOFF -m OFF`

ON command
`mosquitto_pub -t home/OpenMQTTGateway_MEGA/commands/MQTTtoONOFF -m ON`





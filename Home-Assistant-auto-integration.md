So as to enable HASS auto discovery with MQTT you have to uncomment [https://github.com/1technophile/OpenMQTTGateway/blob/0180a0dbd55ed8e0799e30ee84f68070a6f478fa/User_config.h#L99](ZmqttDiscovery )in user_config.h

OMG will use the auto discovery functionnality of home assistant to create sensors and gateways into your HASS instance automaticaly.
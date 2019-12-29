[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

The state of the gateway is published to a will topic
```C++
#define will_Topic "home/OpenMQTTGateway/LWT"
```

When the gateway connect to the broker it publish an "online" message, when the gateway is disconnected the broker will publish an "offline" message to the will topic
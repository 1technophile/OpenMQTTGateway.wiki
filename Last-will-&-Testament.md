The state of the gateway is published to a will topic

`#define will_Topic "home/OpenMQTTGateway/LWT"`

When the gateway connect to the broker it publish an "Online" message, when the gateway is disconnected the broker will publish an "Offline" message to the will topic
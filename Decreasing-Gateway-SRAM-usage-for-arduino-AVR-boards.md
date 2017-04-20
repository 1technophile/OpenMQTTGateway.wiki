So as to decrease the SRAm usage of the gateway you can decrease two parameters:

Into pubsublicent.h

`#define MQTT_MAX_PACKET_SIZE 128`

Into IRremoteInt.h

`#define RAWBUF  101  // Maximum length of raw duration buffer`
So as to decrease the SRAm usage of the gateway you can decrease one or several of the following parameters:

Into pubsublicent.h

`#define MQTT_MAX_PACKET_SIZE 128`

Into IRremoteInt.h

`#define RAWBUF  101  // Maximum length of raw duration buffer`

Into RCSwitch.h.h

`#define RCSWITCH_MAX_CHANGES 67`

Into OpenMQTTGateway.ino reduce the size of ReceivedSignal buffer, for instance:

`unsigned long ReceivedSignal[6][2] ={{0,0},{0,0},{0,0},{0,0},{0,0},{0,0}};`
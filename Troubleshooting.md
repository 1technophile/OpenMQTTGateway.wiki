### Compilation error
**You should not have a compilation error if you use the versions of the libraries linked into the libraries folder**, 

this badge [![Build Status](https://travis-ci.org/1technophile/OpenMQTTGateway.svg?branch=master)](https://travis-ci.org/1technophile/OpenMQTTGateway) show you the state of the compilation of the master. If you see a green badge this means that the code compilation is OK with the configuration given in the wiki. Check your IDE environment version, boards version, libraries version before submitting an issue or a question to the tchat

### Not able to send or receive RF or IR 
→ Verify your power supply voltage with a multimeter, it should be 5V (can be 12V for FS1000A emitter),  please note that on NodeMCU V3 the Vin does not supply 5V contrary to NodeMCU V1

→ Verify your wiring

→ To eliminate issues of OpenMqttGateway or you home controller try uploading basic examples from the libraries directly (like [SendDemo](https://github.com/sui77/rc-switch/tree/master/examples/SendDemo) for RF or IRSendDemo for IR) and execute them. If it doesn't work this means that you have mostly an issue related with your hardware or due to IDE/library version used.

Regarding the IR led emitter you can replace it with a normal led and see if it light on when you send an mqtt command

→ If you are only unable to receive RF on nodemcu:

try with D2 instead of D3
and put
define RF_RECEIVER_PIN 4 // D2 on nodemcu
in config_rf.h
instead of
define RF_RECEIVER_PIN 0 // D3 on nodemcu

### Exception seen on serial monitor:
Hey I got a callback 
malloc
memcpy
7
Exception (2):

→ You are not using the last update of ESP8266 into board manager, go to your Arduino IDE and update it, should be at least 2.3.0


If you didn't find your answer here post a question to the chat room:
[![Gitter chat](https://img.shields.io/gitter/room/nwjs/nw.js.svg)](https://gitter.im/OpenMQTTGateway/Questions_support)
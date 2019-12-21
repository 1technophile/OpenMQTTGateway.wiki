[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## Quick Overview: Arduino Modules
### Possible Module Combinations with Arduino
These combinations are suggestions made from a work of @hannesdi and @1technophile you can of course change the pinout and combination according to your needs.

The complete pinout can be found on this [google sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTCcTE9KC6y811344aHYA5G_Punt0RrdsNyLknMFDOHfha7IsGfbGCtAFJFkfzhaMLNsGrb3tTXHrhn/pubhtml?gid=1617051124&single=true)
and the compatible parts [here](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)

Define the pins you want to use for your gateways into each 'config_XX.h`. Example so as to define the pin of your RF receiver and transmitter if you don't use the ones per defaults go to config_RF.h

[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_IR.png)](../wiki/Arduino-IR-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_RF.png)](../wiki/Arduino-RF-Send-and-Receive)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_BT.png)](../wiki/Arduino-BT-Module)
[![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/Wiki_module_DHT.png)](../wiki/Arduino-DHT-Modules)

**Arduino + IR + RF + BT + DHT**


## Software setup

**IMPORTANT NOTE: On arduino UNO comment the following line**
**`#define IR_USE_TIMER2`** line 137
**and uncomment `#define IR_USE_TIMER1 `** line 138
**into the library <library>IRremote/boarddefs.h so as to free pin D3 for RF_RECEIVER_PIN and assign IR Led emitter to D9**

Once the setup is done you can now go to the gateways/sensors you want to setup:

>>[IR Send and Receive](../wiki/Arduino-IR-Send-and-Receive)

>>[RF Send and Receive](../wiki/Arduino-RF-Send-and-Receive)

>>[Bluetooth LE Module](../wiki/Arduino-BT-Module) 

>>[DHT Modules](../wiki/Arduino-DHT-Modules) 

>>[PIR Modules](../wiki/PIR-Modules) 

>>[All in One Gateway IR+RF+BT+DHT](../wiki/Arduino-AllInOne)

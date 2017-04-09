
## RF gateway
### Receiving data from RF signal

Subscribe to the base topic "home" with mosquitto:

`    sudo mosquitto_sub -t home/# -v`

Generate your RF signals by pressing a remote button or other and you will see :

`home/433toMQTT 1312084 `

`home/433toMQTTAdvanced Value 1312084 Bit 24 Delay 319 Protocol 1`

`home/433toMQTT 1312095`

`home/433toMQTTAdvanced Value 1312095 Bit 24 Delay 319 Protocol 1`

The 433toMQTTAdvanced subject values enables you to know which protocol and pulselength to use, in this case protocol 1 is the RCSwitch default and Delay 319 is close to 350 the default we don"t need to specify pulselength and procotol when sending commands.
If the procotol was not 1 and the delay far from 320 you will have to specify these parameters when sending (see below).

### Send data by MQTT to convert it on RF signal 
    `mosquitto_pub -t home/commands/MQTTto433 -m 1315156`

This command will send by RF the code 1315156 and use the default parameters (protocol 1, delay 350)

Arduino IDE serial data received when publishing data by MQTT

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_serial1.jpg)

We see that the Arduino receive the value 1315156 on the MQTT subject "MQTTto433" and send the data by RF

Arduino IDE serial data received when receiving data by 433Mhz

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_serial2.jpg)

For RF if you want to use a different RCswitch protocol put inside your topic 433_2, 2 representing the protocol you want to use.

For RF if you want to use a pulselength 315 put inside your topic PLSL_315

Example:
`mosquitto_pub -t home/commands/PLSL_315/433_4 -m 1315156`
will make RCswitch use the protocol 4 with a pulselength of 315ms

RF supported protocols:
* 433_1
* 433_2
* 433_3
* 433_4
* 433_5
* 433_6

If you don’t want to use special parameters for RF just publish your data into “home/commands/MQTTto433”


##IR gateway
If you already subscribed to 
`mosquitto_sub -t home/# -v`
And press your IR remote control in front of the receiver led you should see the following messages for example:

`home/sensors/ir 875849879 `

`home/IRtoMQTTAdvanced Value 875849879 Bit 32 Protocol 7`

To know the name of the protocol corresponding to the number X (X=7 in our case), go to IRRemote header file definition and go to the protocol number X, RC5 = 1, RC6 = 2...
[For ESP8266](https://github.com/markszabo/IRremoteESP8266/blob/master/IRremoteESP8266.h)
[For Arduino](https://github.com/z3t0/Arduino-IRremote/blob/master/IRremote.h)
For number 7 it is samsung protocol

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_serial3.jpg)

You can take this code and try to reproduce it with the gateway. With the IR gateway you need to put on the topic the protocol you want to use to send the signal, the different protocols implemented are the following, the MQTT keyword to include is between "":
* “IR_G"
* “IR_Sony"
* “IR_COOLIX"
* “IR_Whynter"
* “IR_NEC"
* “IR_DISH"
* “IR_Sharp"
* “IR_SAMSUNG"
* “IR_RC5"

For example if I want to send a command to a sony TV you can use the following command:

`mosquitto_pub -t home/commands/IR_Sony -m 3609272523`

The code after the -m represent the value you want to send.

If you don’t want to use special parameters for IR just publish your data into “home/commands/MQTTtoIR”

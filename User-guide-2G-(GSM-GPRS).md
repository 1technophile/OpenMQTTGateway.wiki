
## 2G gateway

Level of complexity: high

### Receiving SMS from 2G

Subscribe to the base topic "home" with mosquitto:

`    sudo mosquitto_sub -t +/# -v`

Generate your SMS by sending an SMS to the phone number of the A6/A7 SIM card you will see :

`home/433toMQTT 1312084 `

`home/433toMQTTAdvanced Value 1312084 Bit 24 Delay 319 Protocol 1`

`home/433toMQTT 1312095`

`home/433toMQTTAdvanced Value 1312095 Bit 24 Delay 319 Protocol 1`

### Send data by MQTT to send an SMS message with A6/7

    `sudo mosquitto_pub -t home/OpenMQTTGateway/commands/MQTTto2G/PHO_0123456789 -m "hello"`

This command will send by SMS the sentence "hello" and use the phone number 0123456789

Arduino IDE serial data received when publishing data by MQTT

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_serial1.jpg)

We see that the Arduino receive the value 1315156 on the MQTT subject "MQTTto433" and send the data by RF

Arduino IDE serial data received when receiving data by 433Mhz

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_serial_2G.jpg)

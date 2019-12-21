[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)


## RF Pilight gateway

Level of complexity: low

### Receiving data from RF signal

Subscribe to all topics with mosquitto:

`    sudo mosquitto_sub -t +/# -v`

Generate your RF signals by pressing a remote button or other and you will see :

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_Pilight_Digoo-DG-R8S.png)

### Send data by MQTT to convert it on RF signal 
**ON**

`mosquitto_pub -t "home/OpenMQTTGateway/commands/MQTTtoPilight" -m '{"message":"{\"systemcode\":12,\"unitcode\":22,\"on\":1}","protocol":"elro_400_switch"}'`

**OFF**

`mosquitto_pub -t "home/OpenMQTTGateway/commands/MQTTtoPilight" -m '{"message":"{\"systemcode\":12,\"unitcode\":22,\"off\":1}","protocol":"elro_400_switch"}'`

Theses commands will send by RF the signals to actuate an elro_400 switch

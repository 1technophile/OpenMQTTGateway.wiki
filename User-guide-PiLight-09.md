
## RF Pilight gateway

Level of complexity: low

### Receiving data from RF signal

Subscribe to all topics with mosquitto:

`    sudo mosquitto_sub -t +/# -v`

Generate your RF signals by pressing a remote button or other and you will see :

![](https://github.com/1technophile/OpenMQTTGateway/blob/master/img/OpenMQTTGateway_Pilight_Digoo-DG-R8S.png)

### Send data by MQTT to convert it on RF signal 
**ON**

`home/OpenMQTTGateway/commands/MQTTtoPilight {"message":"{\"systemcode\":21,\"unitcode\":4,\"on\":1}","protocol":"elro_800_switch","length":"","repeats":103,"status":2}`

**OFF**

`home/OpenMQTTGateway/commands/MQTTtoPilight {"message":"{\"systemcode\":21,\"unitcode\":4,\"off\":1}","protocol":"elro_800_switch","length":"","repeats":103,"status":2}`

Theses commands will send by RF the signals to actuate an elro_400 switch

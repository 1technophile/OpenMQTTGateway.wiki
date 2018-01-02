
## Bluetooth Low Energy gateway

Level of complexity: Moderate

### Receiving signals from BLE beacon devices 
_NOTE: HM-10 or HM-11 module needed if you are not using ESP32; configure in `user_config.h`_

The BT gateway module for OpenMQTTGateway enables the detection of BLE beacons and their signal strength.  Generally BLE devices will not broadcast if they are paired so you may need to ensure your beacons is unpaired before it will be seen by the gateway.

### Testing
Subscribe to all the topics with mosquitto:

`    sudo mosquitto_sub -t +/# -v`

If beacons are detected the gateway will periodically publish messages to MQTT (beacons must not be paired, see above):

`home/BTtoMQTT/445F3666113E -085`

`home/BTtoMQTT/7F04B36BA3F2 -085`

`home/BTtoMQTT/63F9FE29FBC2 -088`

`home/BTtoMQTT/CCCCCCCD1A4C -075`

`home/BTtoMQTT/445F3666113E -086`

`home/BTtoMQTT/7F04B36BA3F2 -086`

`home/BTtoMQTT/462C2834FFE1 -090`

`home/BTtoMQTT/63F9FE29FBC2 -085`

The subtopic after `home/BTtoMQTT/` is the MAC address of the Bluetooth low energy beacon.  The message value is the [RSSI signal level](https://www.metageek.com/training/resources/understanding-rssi.html) from which you may deduce the relative distance to the device.

Note that you can find apps to simulate beacons and do some tests like [Beacon simulator](https://play.google.com/store/apps/details?id=net.alea.beaconsimulator)

IOS version >=10 devices advertise without an extra app a mac address, nevertheless this address [changes randomly](../issues/71) and cannot be used for presence detection. You must install an app to advertise a fixed MAC adress.

Tested version of HM10 firmware: V545, V549, v550 ([V533 doesn't work](https://community.home-assistant.io/t/433mhz-infrared-ir-to-and-from-mqtt-on-esp8266/6779/243?u=1technophile))
To check your hm10 firmware version upload a serial sketch to the nodemcu (this will enable communication directly with the hm10) and launch the command:
`AT+VERR?`

More info about HM-10 is [available here](http://www.martyncurrey.com/hm-10-bluetooth-4ble-modules/)
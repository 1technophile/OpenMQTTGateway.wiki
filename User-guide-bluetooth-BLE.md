
## Bluetooth Low Energy gateway

Level of complexity: middle

### Receiving signal from beacons BLE devices (HM-10 or 11 module is needed, set it in user_config.h)

The BT gateway enables to detect BLE beacons and their signal strength, the BLE beacons must not be paired with other devices so as to be seen by the gateway.

Subscribe to the base topic "home" with mosquitto:

`    sudo mosquitto_sub -t home/# -v`

If beacons are detected the gateway will publish to MQTT (beacons must not be paired to be seen):

`home/BTtoMQTT/445F3666113E -085`

`home/BTtoMQTT/7F04B36BA3F2 -085`

`home/BTtoMQTT/63F9FE29FBC2 -088`

`home/BTtoMQTT/CCCCCCCD1A4C -075`

`home/BTtoMQTT/445F3666113E -086`

`home/BTtoMQTT/7F04B36BA3F2 -086`

`home/BTtoMQTT/462C2834FFE1 -090`

`home/BTtoMQTT/63F9FE29FBC2 -085`

The topic after home/BTtoMQTT/ is the MAC adress of the bluetooth low energy beacon, the value is the RSSI signal, this RSSI signal enables you to deduct the distance of the device.

Note that you can find apps to simulate beacons and do some tests like [Beacon simulator](https://play.google.com/store/apps/details?id=net.alea.beaconsimulator)

IOS version >=10 devices advertise without an extra app a mac adress, nevertheless this adress [changes randomly](../issues/71) and cannot be used for presence detection. You must install an app to advertise a fixed MAC adress.

Tested version of HM10 firmware V545, V549, v550 ([V533 doesn't work](https://community.home-assistant.io/t/433mhz-infrared-ir-to-and-from-mqtt-on-esp8266/6779/243?u=1technophile))
To check your hm10 firmware version upload a serial sketch to the nodemcu (this will enable to talk directly to the hm10) and launch the command:
AT+VERR?

More info about HM 10 [here](http://www.martyncurrey.com/hm-10-bluetooth-4ble-modules/)
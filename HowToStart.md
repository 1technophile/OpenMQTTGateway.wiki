### First step is to find the board suitable for your need, you have the choice between wifi and ethernet devices:

Wifi:
* ESP8266
* ESP32
* SONOFF RF Bridge
* Sonoff RF
* Sonoff Basic

Ethernet
* Arduino Mega with an ethernet shield
* Arduino Uno with an ethernet shield

Arduino + ethernet shields enables faster responsiveness of the gateway and a reliable connection. 

The ESP platform is more flexible in term of installation (no need of an ethernet cable) but is less reliable in term of communication. It has more modules or possibilities compared to arduino.

To have a good overview of the compatibilities per board you can refer to [this sheet](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1098440301).

The choice between these boards will depend on your knowledge and your requirements in terms of reliability, situation, modules wanted.

### Once you have choosen your board you have 2 choices:
* For ESP8266 & ESP32, download a ready to upload bin file, uncompress it and upload it by [Nodemcu Pyflasher for ESP8266](https://github.com/marcelstoer/nodemcu-pyflasher/releases) or the [espressif flashtool for esp32](https://www.espressif.com/en/products/hardware/esp32/resources). For ESP32 see these [detailled instrutions](https://github.com/1technophile/OpenMQTTGateway/wiki/How-to-upload-ESP32-binary).
With these methods you can't tweak the parameters of your setup (pins for example) but you don't need to tweak if the standard config files correspond to your needs (BLE on ESP32 for example). If you choose this method you can go directy to this [section](HowToStart#you-are-now-ready-to-do-the-harware--software-setup--by-following-the-links-below).

* For ESP8266, ESP32 and Arduino - Download the CODE, open the **folder** with [platformio](https://platformio.org/install/ide?install=vscode)
Open the platformio.ini file and uncomment the default_envs line corresponding to your board like below.
With this method you will be able to change all the configuration parameters.

`default_envs = esp32dev-ble`

Go to the corresponding env definition
```INI
[env:esp32dev-ble]
platform = ${com.esp32_platform}
board = esp32dev
board_build.partitions = min_spiffs.csv
lib_deps =
  ${com-esp.lib_deps}
  ${libraries.ble}
build_flags = 
  ${com-esp.build_flags}
  '-DZgatewayBT="BT"'
  '-DGateway_Name="OpenMQTTGateway_ESP32_BLE"'
```
And add your upload method:
* By serial 
```INI
upload_port = COM[8]
upload_speed = 512000
```
* By Over the air upload
```INI
upload_protocol = espota
upload_port = 192.168.1.111
upload_flags =
  --auth=OTAPASSWORD
upload_speed = 512000
```

### Connect to your network and broker
So as to connect the board to your network you can follow [this guide](Wifi-and-mqtt-connection)

### You are now ready to do the **harware & software setup ** by following the links below:

>[Arduino](../wiki/Module-Overview-Arduino)

>[ESP8266](../wiki/Module-Overview-ESP8266)

>[ESP32](../wiki/Module-Overview-ESP32)

>[Sonoff RF Bridge Gateway](../wiki/Sonoff-RFB)

Once these installations steps are done you can go to the user guides & the home integration chapter of the wiki.

You can also do the software configuration with the tool proposed by http://www.quickiots.com
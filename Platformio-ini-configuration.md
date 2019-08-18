
Ucomment the environment corresponding to our board by removing the ";" in front of it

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

Special instructions so as to avoid issue [Sketch too big](https://github.com/nkolban/esp32-snippets/issues/441) at build time:
* copy misc/default.csv into /Arduino/hardware/arduino-esp32\tools\partitions
* locate the name of the ESP32 board you are using in your arduino IDE (example DOIT ESP32 DEVKIT V1)
* change the following value in boards.txt from /Arduino/hardware\espressif\arduino-esp32
from:
`esp32doit-devkit-v1.upload.maximum_size=1310720`
to
`esp32doit-devkit-v1.upload.maximum_size=1638400`

These manipulations will enable you to have enough place to load the ESP32 BLE program
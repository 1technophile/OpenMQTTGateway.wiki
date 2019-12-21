[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

## SONOFF RF BRIDGE - RF Send and Receive 

### Prerequisites
* A sonoff RF Bridge 
* An FTDI adapter

Available in [parts list](https://docs.google.com/spreadsheets/d/1_5fQjAixzRtepkykmL-3uN3G5bLfQ0zMajM9OBZ1bx0/edit#gid=1323184277)
### Hardware setup:

If you prefer video instructions you can follow [the tutorial of DrZzs](https://livetamsu.site/talkvideo/Ega4U1KRlso/sonoff-rf-bridge-w-mqtt-home-assistant)

* Open the Sonoff RF Bridge by inserting a knife between the top plate and the box. Depending on which version of the bridge you have, you may have to remove the small rubber pads on the button which are hiding case screws. 

<img src="https://github.com/1technophile/OpenMQTTGateway/raw/master/img/OpenMQTTGateway_SONOFF_RF_Bridge_disassembly.jpg" width="300"/>

* Solder if needed 4 pins to the plate at the ESP8285 location
* Connect an FTDI adapter (RX to TX and TX to RX, gnd to gnd, 3,3v to 3,3v) to the sonoff rf bridge

<img src="https://github.com/1technophile/OpenMQTTGateway/raw/master/img/OpenMQTTGateway_SONOFF_RF_Bridge_FTDI.jpg" width="400"/>

If you have the new model take a look [here](https://user-images.githubusercontent.com/9037329/32413826-e5ec45e6-c219-11e7-9596-d1eb112d6951.png) the pins are circled in red

* Press the reset button on the side of the Sonoff RF Bridge meanwhile connect the ftdi to your PC usb port
* The green left led should be ON

<img src="https://github.com/1technophile/OpenMQTTGateway/raw/master/img/OpenMQTTGateway_SONOFF_RF_Bridge_green_led.jpg" width="400"/>

* Release after 5 seconds the reset button
* Put the little switch inside the esp to OFF (this will free the serial port for the firmware upload)

### Software setup:

Uncomment in [user_config](https://github.com/1technophile/OpenMQTTGateway/blob/master/main/User_config.h) 

`#define ZgatewaySRFB`

All the others gateway/config/sensors must be commented 

Upload the program with [platformio](https://platformio.org/install/ide?install=vscode), you can use the white arrow of the bottom blue bar.

If you want to add Infrared to SONOFF RF Bridge you can follow this tutorial:
https://1technophile.blogspot.fr/2018/02/adding-infrared-emitter-to-sonoff-rf.html

Here is the schematics:

<img src="https://github.com/1technophile/OpenMQTTGateway/raw/master/img/OpenMQTTgateway_ESP8285_Addon_IR.png" width="500"/>


The user guide of RF Bridge with OpenMQTTGateway is available [here](https://github.com/1technophile/OpenMQTTGateway/wiki/User-guide-SRFB).
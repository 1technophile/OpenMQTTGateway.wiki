# The FASTLED modul support with version v0.9.2 two different operation modes
1. control one specifiic RGB LED
* Set color
* Set blink
2. Start fire animation (Fire2012)
# Hardware wiring
Theoreticaly it should be possible to use every free IO pin. But after some tests only pin D2 works at WEMOS D1. Other platforms can work.
The default setting use NEOPIXEL (WS2812B). The simplest wiring is direct connect D2 to data pin of LED stripe and connect VCC/GND to power source. It should also add an capacitor.



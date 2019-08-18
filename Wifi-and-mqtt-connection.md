
You can either use the parameters set directly on config files or the wifimanager web portal to connect OMG to your wifi and broker:

#### With wifi manager portal upload the code to your ESP32, search for your device by wifi and connect to it,
* Select your wifi
* Set your wifi password
* Set your MQTT Server IP
* Set your MQTT Server username (not compulsory)
* Set your MQTT Server password (not compulsory)

The ESP restart and connect to your network. Note that your credentials are saved into the ESP memory, if you want to redo the configuration you have to erase the ESP memory by using:
`platformio run --target erase`

**The default password for wifi manager is "your_password"**

You can also use the manual setup below

#### With manual setup define your MQTT server and network parameters into this section of the file `User_config.h`.

```C++
/*-------------DEFINE YOUR MQTT & NETWORK PARAMETERS BELOW----------------*/

//MQTT Parameters definition
#define mqtt_server "192.168.1.17"
#define mqtt_user "your_username" // not compulsory only if your broker needs authentication
#define mqtt_password "your_password" // not compulsory only if your broker needs authentication
// Update these with values suitable for your network.
#define wifi_ssid "wifi_name"
#define wifi_password "password"
```

The values below are optional if you want to use these parameters uncomment line 158 of `OpenMQTTGateway.ino`.

```C++
const byte ip[] = { 192, 168, 1, 99 }; // ip adress
const byte gateway[] = { 192, 168, 1, 1 }; //ip adress
const byte dns[] = { 192, 168, 1, 1 }; //ip adress
const byte subnet[] = { 255, 255, 255, 0 }; //ip adress
```

Upload the program with [platformio](https://platformio.org/install/ide?install=vscode), you can use the white arrow of the bottom blue bar.

If the connection to Mosquitto is ok you should see on the serial monitor `connected` & `subscription OK`.

On your broker you should see:
`home/OpenMQTTGateway/LWT Online`
`home/OpenMQTTGateway/version`
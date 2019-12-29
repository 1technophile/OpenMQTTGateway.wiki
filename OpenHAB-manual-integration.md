[_Doc for OMG >= v0.9.3 is now here_](http://docs.openmqttgateway.com)

# MQTT 2 manual setup >=Openhab2.4
You should have a mqtt broker installed (either mosquitto or the OpenHAB2 embedded one)

In paper UI
* In bindings add the MQTT Things binding
* Inbox > MQTT Things binding > Add manualy >MQTT Broker : configure your borker
* Inbox > MQTT Things binding > Add manualy >Generic MQTT Thing : select your previously configured broker as a bridge and enter your thing definition (example RF plug, weather station, PIR sensor)
* Configuration > Things > "Your thing" : click on + and add one channel for each thing parameter (example for a weather station, you will have one channel for the temperature, one channel for the humidity etc..)
* For a state channel define the MQTT topic like this:

## For a mi flora or mi jia temperature :

`home/+/BTtoMQTT/C47C9999D1B8`

* Click on show more

* And add in "Incoming values transformation"

`JSONPATH:$.tem`

* Click on Save

* Repeat for each channels and each things
* Configuration > Things > "Your thing" : click on a channel and add 1 or several items per channel defining what you want to display in the sitemap
or
* Define your items in an item file like this by refering to your mqtt things channels:
For a mi flora and mi jia

```
// MI JIA
Number humidity		"Humidité air[%.1f %%]" <water>		    {channel="mqtt:topic:dc2222e6:humidite-mijia"}
Number temperature 	"Température[%.1f °C]"  <temperature>	    {channel="mqtt:topic:dc2222e6:temperature-mijia"}
Number battery   	"Batterie capteur[%.1f %]"<volt>	    {channel="mqtt:topic:dc2222e6:batterie-mijia"}

// MI FLORA
Number humidity_P	"Hygrométrie plante[%.1f %%]" <water>	    {channel="mqtt:topic:1fb33334:humidite-miflora"}
Number temperature_P 	"Température plante[%.1f °C]" <temperature> {channel="mqtt:topic:1fb33334:temperature-miflora"}
Number fertility_P	"Fertilité plante[%.1f uS/cm]" 	            {channel="mqtt:topic:1fb33334:fertilite-miflora"}
Number lux_P		"Luminiosité plante[%.1f lux]"              {channel="mqtt:topic:1fb33334:lux-miflora"}
```
## For a switch channel, add a channel by choosing the type "On/Off switch"

 define the MQTT state topic like this:
`home/+/433toMQTT`

* Click on show more

* add in "Incoming values transformation"
`JSONPATH:$.value`

* define the command topic like this:
`home/+/commands/MQTTto433`

* add the value corresponding to ON state and to OFF state
1312081
1312084

* Click on Save

* Repeat for each channels and each things

* Configuration > Things > "Your thing" : click on a channel and add 1 or several switch per channel 
or
* Define your items in an item file like this by refering to your mqtt thing channel:

`Switch OMGSwitch "Prise 1" <poweroutlet> {channel="mqtt:topic:08998877:Power1"}`


# Presence detection (from @rickitaly)

in thing file:

```
Thing mqtt:topic:omgentrance (mqtt:broker:localBroker) {
Channels:
    Type string : blepresence "People Presence"  [ stateTopic="home/home_presence/OpenMQTTGatewayEntrance"]
}
```

in item file

```
String OMG_BLE_Entrance "BLE Entrance Detector" { channel="mqtt:topic:omgentrance:blepresence" }

Switch   Presence_Keys_Rick      "Rick's Keys"       <keyring>      (People, gKeys)        {expire="240s,OFF"}
```

In rule file:

```
rule "BLE Presence Detector"
when
Item OMG_BLE_Entrance received update
then
val String msg = (OMG_BLE_Entrance.state as StringType).toString
val String id  = transform("JSONPATH", "$.id", msg).toString
if(id == "xx:xx:xx:xx:xx:xx")
    Presence_Keys_Rick.postUpdate(ON)
end
```

# Mi flora and mi jia integration OpenHAB<2.4
In item file add:
## For MI JIA
```
Number humidity_P		"Humidity MJ[%.1f %%]" 		    	<water>			(Humidity, GF_SA)		    {mqtt="<[broker:home/+/BTtoMQTT/4C65A8D03C79:state:JSONPATH($.hum)]"}
Number temperature_P 	"Temperature MJ[%.1f °C]" 	        <temperature>	(Temperature, GF_SA)	    {mqtt="<[broker:home/+/BTtoMQTT/4C65A8D03C79:state:JSONPATH($.tem)]"}
Number battery_P   	"Battery MJ[%.1f %]" 	            <volt>	        (energy, GF_SA)	            {mqtt="<[broker:home/+/BTtoMQTT/4C65A8D03C79:state:JSONPATH($.batt)]"}
```
## For MI FLORA
```
Number humidity		"Hygrometry [%.1f %%]" 	<water>	            (Humidity, GF_JA)		    {mqtt="<[broker:home/+/BTtoMQTT/C47C8D65D1B8:state:JSONPATH($.moi)]"}
Number temperature 	"Temperature [%.1f °C]" 	<temperature>	    (Temperature, GF_JA)	    {mqtt="<[broker:home/+/BTtoMQTT/C47C8D65D1B8:state:JSONPATH($.tem)]"}
Number fertility		"Fertility[%.1f uS/cm]" 					(Fertility, GF_JA)		    {mqtt="<[broker:home/+/BTtoMQTT/C47C8D65D1B8:state:JSONPATH($.fer)]"}
Number lux			"Luminiosity[%.1f lux]" 					(Lux, GF_JA)			    {mqtt="<[broker:home/+/BTtoMQTT/C47C8D65D1B8:state:JSONPATH($.lux)]"}
```
NEXT INFOS TO BE UPDATED WITH JSON FUNCTIONNALITY this works only if 
`#define simplePublishing true`
&
`#define simpleReceiving true`
are uncommented

The integration has to be done in the sitemap and the item file.
On the sitemap file just add a normal switch like below :
`Switch item=PlugSwitch1`

`Switch item=IRtest`

On the item file we will precise how OpenHAB will link the switch to the mqtt subject, the following text must be in one line :

```
Switch PlugSwitch1 "Test" {mqtt=">[broker: home/OpenMQTTGateway/MQTTto433:command:ON:1312081],>[broker:home/OpenMQTTGateway/MQTTto433:command:OFF:1312084],<[broker: home/OpenMQTTGateway/433toMQTT:state:ON:1312081],<[broker: home/OpenMQTTGateway/433toMQTT:state:OFF:1312084]", autoupdate="false"}
```

```
Switch IRtest "IR" <light> (GF_JA,Plugsm) {mqtt=">[broker:home/OpenMQTTGateway/commands/IR_GC:command:ON:38000,1,1,171,171,21,64,21,21,21,21,21,21,21,21,21,21,21,21,21,64,21,64,21,21,21,21,21,21,21,21,21,21,21,21,21,64,21,21,21,21,21,21,21,64,21,21,21,21,21,21,21,21,21,64,21,64,21,64,21,21,21,64,21,64,21,64,21,64,21,1114]"}
```

Where broker is the name of your broker defined in your openhab config file.

home/OpenMQTTGateway/MQTTto433 is the subject for outgoing states and home/OpenMQTTGateway/433toMQTT for the incomming command, home/OpenMQTTGateway/MQTTto433 is either changed by the acknowledgment of the gateway or by a physical action on a remote sending the defined code 1312081 or 1312084.

This definition enable to power ON and OFF the switch from OpenHAB and also to update the state of the switch into OpenHAB if you use the remote control.

For IR the principe is the same just change the subject and the values
```
Switch PlugSwitch2  "Test2"  {mqtt=">[broker: home/OpenMQTTGateway/commands/IR_SAMSUNG:command:ON:3772793023],>[broker:home/OpenMQTTGateway/commands/IR_SAMSUNG:command:OFF:3772793023]"}
```

I removed the incoming commands  begining by "<" due to the fact that for IR it is less interesting compared to RF to have the incoming signal to update the switch test. Mainly due to the directional characteristic of infrared signals.
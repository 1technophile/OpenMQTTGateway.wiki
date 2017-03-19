Declare a switch into your yaml file following these example

# For RF (thanks @ekim from the HA forum)
switch:
  - platform: mqtt
    name: "outlet5"
    state_topic: "home/commands/433toMQTT"
    command_topic: "home/commands/MQTTto433/PLSL_180/433_1"
    payload_on: "5321987"
    payload_off: "5321996"
    optimistic: true
    retain: true

# For IR (thanks @craigcarps from the HA forum)
switch:
- platform: mqtt
name: "tvonoff"
state_topic: "home/sensors/ir"
command_topic: "home/commands/IR_SAMSUNG"
payload_on: "3772793023"
payload_off: "3772793023"
optimistic: true
retain: true
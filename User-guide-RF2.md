RF2 gateway enables to send commnd to RF devices with the KAKU protocol. DIO chacon devices are an example.
It uses the same pinout as the RF gateway and both gateways can be used on the same setup.

So as to get the code of your remotes use ShowReceivedCode from the library below
https://github.com/1technophile/NewRemoteSwitch

Once you get the infos publish the parameters with mqtt like that for off:
`sudo mosquitto_pub -t home/commands/MQTTtoRF2/CODE_8233243/UNIT_0/PERIOD_272 -m 0`
for on:
`sudo mosquitto_pub -t home/commands/MQTTtoRF2/CODE_8233243/UNIT_0/PERIOD_272 -m 1`
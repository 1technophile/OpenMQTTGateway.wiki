So as to decrease the SRAM usage of the gateway you can decrease one or several of the following parameters:

Into IRremoteInt.h

`#define RAWBUF  101  // Maximum length of raw duration buffer`

Into RCSwitch.h.h

`#define RCSWITCH_MAX_CHANGES 67`

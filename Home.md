Welcome to the homebridge-samsungtvht wiki!

# Useful Resources:

## Power Control
### Turning On
Most of the Samsung TVs that this plugin work with switch off their Ethernet port when turned off, so you cannot use a LAN-based remote control to turn them on.
The only way to turn the TV on is with HDMI-CEC.
If you have a raspberry pi connected to a spare HDMI-CEC port, then you can use the cec-client to turn on the TV over HDMI-CEC. 
The command to turn on the TV is:
xxx

If you have an Apple TV connected to your TV, you can install the [homebridge-apple-tv-remote](https://github.com/lukasroegner/homebridge-apple-tv-) plugin, and then use a switch in homebridge to turn on (wake) the Apple TV. Homebridge can then be controlled by a curl command.
My curl command for my Apple TV switch on is:
xxx

### Turning Off
Turning off the TV can happen via the remote control command over the LAN. The most common key code to turn off the TV or HT is:
* TV: KEY_POWEROFF
* HT: BD_KEY_POWER



## Key Codes

### SOURCE Key Code
The TV uses KEY_SOURCE, but the HT ignores this command.
Unfortunately, I do not know the key code for the Home Theater SOURCE button. If anyone knows it, please let me know.

### Sites Listing Key Codes
SamyGo, an old but good site for Samsung key codes:
https://wiki.samygo.tv/index.php?title=Key_codes

samsung-tv-control, a github project for controlling the Samsung TV. He has a key code list:
https://github.com/Toxblh/samsung-tv-control/blob/master/src/keys.ts

Samsung developer documentation, has some but not many key codes:
https://developer.samsung.com/smarttv/develop/legacy-platform-library/ref00006/tvkeyvalue_object.html

Samsung TV Bindings on openhab, has a large list of key codes:
https://docs.openhab.org/v2.1/addons/bindings/samsungtv1/readme.html

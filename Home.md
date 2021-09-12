Welcome to the homebridge-samsungtvht wiki!

# Useful Resources:

## Power Control
### Turning On
Most of the Samsung TVs (that this plugin work with) switch off their Ethernet port when turned off, so you cannot use a LAN-based remote control to turn them on. The only way to turn the TV on is with HDMI-CEC or an IR remote control.
If you have Homebridge running on a raspberry pi, you can connect the raspberry pi HDMI port to a spare HDMI-CEC port on your TV, and then use the cec-client to turn the TV on over HDMI-CEC. 
You can use any cec-client command you like. Useful commands to turn on the TV are:
* `echo 'on 0' | cec-client -s -d 1` Turn on device 0 (TV). For the Home Theater (HT), use device 5 (receiver).
* `echo 'tx 1F:82:10:00' | cec-client -s -d 1` Set the TV to HDMI input 1, and turn on if needed.
* `echo 'tx 1F:82:20:00' | cec-client -s -d 1` Set the TV to HDMI input 2, and turn on if needed.
* `echo 'tx 1F:82:30:00' | cec-client -s -d 1` Set the TV to HDMI input 3, and turn on if needed.
* `echo 'tx 1F:82:40:00' | cec-client -s -d 1` Set the TV to HDMI input 4, and turn on if needed.
You can see what the CEC commands mean on the [CEC-O-MATIC website](https://www.cec-o-matic.com/). Not every device supports every CEC command, you need to experiment.

NOTE: the -s option for the cec-client means that the client sends a single command, and then quits. Experience has shown that the client sometimes may not quit properly, and also doesn't like running multiple instances at the same time. If the cec-client stops responding, you may need to reboot your raspberry pi.


If you have an Apple TV connected to your TV, you can install the [homebridge-apple-tv-remote](https://github.com/lukasroegner/homebridge-apple-tv-) plugin, and then use a switch in homebridge to turn on (wake) the Apple TV. Homebridge can then be controlled by a curl command.
My curl command for my Apple TV switch on is:

`curl -X PUT http://192.168.x.x:51437/characteristics --header "Content-Type:Application/json" --header "authorization:  xxx-xx-xxx” --data "{ \"characteristics\": [{ \"aid\": 210, \"iid\": 4, \"value\": 1}] }"` 

In this example: 192.168.x.x is the ip address of homebridge, 51437 is the port that homebridge is running on (displayed in homebridge as "Running on port 51437"), 210 is the accessory id (aid), and 4 is the identifier id (iid). Find your aid and iid by going to `http://192.168.x.x:51437/accessories ` in your web browser. You will get a JSON response, put this in any text editor, preferably one that can display JSON formatted, and search for the name you gave your Apple TV switch.


### Turning Off
Turning off the TV can happen via the remote control command over the LAN. The most common key code to turn off the TV or HT is:
* TV: KEY_POWEROFF
* HT: BD_KEY_POWER



## Key Codes

### SOURCE Key Code
Tested and working on my D5000 TV (and likely other D-series)
* KEY_SOURCE - each press selects the next **SOURCE**
* KEY_HDMI - each press selects the next **HDMI** input
* KEY_AV1 - selects the **Ext.** input (and not AV, as indicated by the key code)
* KEY_PCMODE - selects the **PC** input
* KEY_TV - selects the **TV** input (the TV tuner as used for analog or digital TV)

Unfortunately, I do not know the SOURCE key code for the Home Theater SOURCE button. If anyone knows it, please let me know.

To cycle through multiple inputs when SOURCE is selected in the same manner as the TV remote control does, configure two inputs as SOURCE so you can switch between them to send the key code. Name them something like Source and Source Next.

### Sites Listing Key Codes
SamyGo, an old but good site for Samsung key codes:
https://wiki.samygo.tv/index.php?title=Key_codes

samsung-tv-control, a github project for controlling the Samsung TV. He has a key code list:
https://github.com/Toxblh/samsung-tv-control/blob/master/src/keys.ts

Samsung developer documentation, has some but not many key codes:
https://developer.samsung.com/smarttv/develop/legacy-platform-library/ref00006/tvkeyvalue_object.html

Samsung TV Bindings on openhab, has a large list of key codes:
https://docs.openhab.org/v2.1/addons/bindings/samsungtv1/readme.html

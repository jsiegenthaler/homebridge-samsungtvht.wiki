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
Sometimes the name of the key code does not match the function. Some experimentation is needed to find the key code that works for your TV model. If you find any codes where the key code name and the function differ, please let me know and I will document them here.

### TV SOURCE Key Codes
Confirmed working on my D-series D5000 TV and on an ES-series ES8090.

#### Cycle through Sources
Cycle through inputs with each press:
* KEY_SOURCE - each press selects the next **SOURCE**
* KEY_HDMI - each press selects the next **HDMI** input

NOTE: Each press of the SOURCE button (sending of KEY_SOURCE) cycles to the next input source. To do the same in the Apple Home app, you need two SOURCE inputs, so that you can select one and then the other. Name them something like Source and Source Next.

#### Navigation of Source Menu
Alternative configuration of inputs to allow navigation and selection of any source:
* KEY_SOURCE - name the input "Source"
* KEY_UP - name the input "Up"
* KEY_DOWN - name the input "Down"
* KEY_ENTER - name the input  "Enter"

#### Direct Source Selection
Direct selection of inputs means that the desired input is selected directly from the input list with a single tap:
* KEY_TV - selects the **TV** input (the TV tuner as used for analog or digital TV)
* KEY_EXT20 - selects the **HDMI1/AVI** input (and not EXT20, as indicated by the key code)
* KEY_AUTO_ARC_PIP_WIDE - selects the **HDMI2** input (and not AUTO_ARC_PIP_WIDE, as indicated by the key code)
* KEY_AUTO_ARC_PIP_RIGHT_BOTTOM - selects the **HDMI3** input (and not AUTO_ARC_PIP_RIGHT_BOTTOM, as indicated by the key code)
* KEY_AUTO_ARC_AUTOCOLOR_FAIL - selects the **HDMI4** input (and not AUTO_ARC_AUTOCOLOR_FAIL, as indicated by the key code)
* KEY_AV1 - selects the **Ext.** input (and not AV, as indicated by the key code)
* KEY_PCMODE - selects the **PC** input

Unfortunately, I do not know the SOURCE key code for the Home Theater SOURCE button. If anyone knows it, please let me know.

### Volume Control Key Codes
Tested and working on my D5000 TV and my HT-D6500 Home Theater:
* KEY_VOLUP - each press raises the volume by one step
* KEY_VOLDOWN - each press lowers the volume by one step
* KEY_MUTE - each press toggles the mute state on. If muted, sending KEY_VOLUP or KEY_VOLDOWN will unmute.

### Menu and Navigation Control Key Codes
Tested and working on my D5000 TV and my HT-D6500 Home Theater:
* KEY_MENU - show the menu
* KEY_LEFT, KEY_RIGHT, KEY_UP, KEY_DOWN - the navigation arrow buttons
* KEY_ENTER - select a current item
* KEY_TOOLS - show the tools popup screen
* KEY_INFO - show the info popup screen
* KEY_EXIT - exit out of a current screen
* KEY_RETURN - return from a current screen

Note that the HT doesn't let you use the EXIT key to exit from a menu, you have to select an input to close the menu.

### Media Control Key Codes
* KEY_PLAY - play media
* KEY_PAUSE - pause media
* KEY_STOP - stop media
* KEY_REC - record media (if supported by eg a plugged in hard drive
* KEY_REWIND - rewind media
* KEY_FF - fast forward media


## Sites Listing Key Codes
SamyGo, an old but good site for Samsung key codes:
https://wiki.samygo.tv/index.php?title=Key_codes

samsung-tv-control, a github project for controlling the Samsung TV. He has a key code list:
https://github.com/Toxblh/samsung-tv-control/blob/master/src/keys.ts

Samsung developer documentation, has some but not many key codes:
https://developer.samsung.com/smarttv/develop/legacy-platform-library/ref00006/tvkeyvalue_object.html

Samsung TV Bindings on openhab, has a large list of key codes:
https://docs.openhab.org/v2.1/addons/bindings/samsungtv1/readme.html

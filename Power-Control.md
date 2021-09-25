# Turning On Directly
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

# Turning On via Apple TV
If you have an Apple TV connected to your TV, you can install the [homebridge-apple-tv-remote](https://github.com/lukasroegner/homebridge-apple-tv-) plugin, and then use a switch in homebridge to turn on (wake) the Apple TV. Homebridge can then be controlled by a curl command.
My curl command for my Apple TV switch on is:

`curl -X PUT http://192.168.x.x:51437/characteristics --header "Content-Type:Application/json" --header "authorization:  xxx-xx-xxx” --data "{ \"characteristics\": [{ \"aid\": 210, \"iid\": 4, \"value\": 1}] }"` 

In this example: 192.168.x.x is the ip address of homebridge, 51437 is the port that homebridge is running on (displayed in homebridge as "Running on port 51437"), 210 is the accessory id (aid), and 4 is the identifier id (iid). Find your aid and iid by going to `http://192.168.x.x:51437/accessories ` in your web browser. You will get a JSON response, put this in any text editor, preferably one that can display JSON formatted, and search for the name you gave your Apple TV switch.


# Turning Off
Turning off the TV can happen via the remote control command over the LAN. The most common key code to turn off the TV or HT is:
* TV: KEY_POWEROFF
* HT: BD_KEY_POWER

# Detecting Current Power State
The plugin uses pings to determine if the network power is responding, and thus if the TV or HT is turned on. It parses the text in the ping response to see if the device is responding. The response, and thus the text to parse, varies by system, Linux and Windows examples are shown below.

If you are unsure what your system ping response is, put Homebridge in Debug Mode and restart. The plugin will log the ping commands and responses.

## Linux Ping Command and Response, TV is OFF

`[25/09/2021, 07:40:19] [Samsung TV HT] powerStateMonitor: TV pinging device with ping -c 1 -w 20 192.168.0.x`

`[25/09/2021, 07:40:19] [Samsung TV HT] powerStateMonitor: TV ping response: PING 192.168.0.x (192.168.0.x) 56(84) bytes of data.`

`From 192.168.0.100 icmp_seq=1 Destination Host Unreachable`

`--- 192.168.0.150 ping statistics ---`

`1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms`

## Windows Ping Command and Response, TV is OFF

`[25/09/2021, 07:57:12] [Samsung TV HT] powerStateMonitor: Samsung TV DEV pinging device with ping -n 2 -w 20 192.168.0.x`

`[25/09/2021, 07:57:13] [Samsung TV HT] powerStateMonitor: Samsung TV DEV ping response: `

`Pinging 192.168.0.150 with 32 bytes of data:`

`Request timed out.`

`Request timed out.`

`Ping statistics for 192.168.0.150:`

`    Packets: Sent = 2, Received = 0, Lost = 2 (100% loss),`


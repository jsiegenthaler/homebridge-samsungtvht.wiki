The set-top box state can be read and controlled in the iOS Shortcuts app as follows:

## Reading the Current State of the TV or HT (GET)
Currently, the plugin can only read the power status of the TV or HT. I have however documented all possible shortcut characteristics here for possible future use.

In the Shortcuts app, search for **Get the state of HomeName** then select **Get AccessoryName Characteristic**, where Characteristic is one of the following characteristics:

### Characteristic States currently supported by the samsungtvht Plugin:
* **Active**: Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active
* **Configured Name**: The accessory name. See https://developers.homebridge.io/#/characteristic/ConfiguredName
* **Name**: The accessory name as at last restart of Homebridge. See https://developers.homebridge.io/#/characteristic/Name
* **Picture Mode**: The accessory picture mode, Always 1 (STANDARD). See https://developers.homebridge.io/#/characteristic/PictureMode
* **Power Mode Selection**: Operation not supported (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/PowerModeSelection
* **Remote Key**: Operation not supported (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/RemoteKey
* **Sleep Discovery Mode**: Always 1 (ALWAYS_DISCOVERABLE). See https://developers.homebridge.io/#/characteristic/SleepDiscoveryMode

### Characteristic States currently not supported by the samsungtvht Plugin:
* **Active Identifier**: The selected channel, 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier 
* **Closed Captions**: The closed captions state, either 0 (DISABLED) or 1 (ENABLED). See https://developers.homebridge.io/#/characteristic/ClosedCaptions
* **Current Media State**: The accessory current media state, either 0 (PLAY), 1 (PAUSE), 2 (STOP) or 4 (LOADING). See. https://developers.homebridge.io/#/characteristic/CurrentMediaState
* **Target Media State**: The accessory target media state, follows current media state. See https://developers.homebridge.io/#/characteristic/TargetMediaState


## Controlling the TV or HT (SET)

### Controlling via the Accessory
In the Shortcuts app, search for **Control HomeName** then select **Set AccessoryName**
You can only control the items accessible through the Home app tile. Unfortunately, this is an Apple limitation. Hopefully Apple will improve Shortcut’s control in the future. Press and hold to adjust the accessory. Possible controllable items are:

* **Active**: Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active
* **Active Identifier**: The selected input, 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

Note that you can send any key code from the Input list, so feel free to be creative and configure key codes such as KEY_MUTE, KEY_VOLUP, KEY_VOLDOWN as inputs. See the Wiki [Siri](Siri) page for more creative information on how to control your TV or HT using scenes.

### Controlling via the iOS Remote-Control
In the Shortcuts app, search for **Apple TV Remote** then select **Show Remote Control**. 

Running the action **Show remote control for Shortcut Input** (when Shortcut Input is empty) will open the remote control with the last used device selected. Instead of Shortcut input, you can also pass an empty variable.
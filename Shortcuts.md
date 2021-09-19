The set-top box state can be read and controlled in the iOS Shortcuts app as follows:

## Get: Reading the Current State of the TV or HT

In the Shortcuts app, search for **Get the state of HomeName** then select **Get AccessoryName Characteristic**, where Characteristic is one of the following supported characteristics:
* **Active**: Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active
* **Active Identifier**: The selected channel, 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier 
* **Closed Captions**: The closed captions state, either 0 (DISABLED) or 1 (ENABLED). See https://developers.homebridge.io/#/characteristic/ClosedCaptions
* **Configured Name**: The set-top box name. See https://developers.homebridge.io/#/characteristic/ConfiguredName
* **Current Media State**: The set-top box current media state, either 0 (PLAY), 1 (PAUSE), 2 (STOP) or 4 (LOADING). See. https://developers.homebridge.io/#/characteristic/CurrentMediaState
* **Name**: The set-top box name as at last restart of Homebridge. See https://developers.homebridge.io/#/characteristic/Name
* **Picture Mode**: The set-top box picture mode, Always 1 (STANDARD). See https://developers.homebridge.io/#/characteristic/PictureMode
* **Power Mode Selection**: Operation not supported (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/PowerModeSelection
* **Remote Key**: Operation not supported (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/RemoteKey
* **Sleep Discovery Mode**: Always 1 (ALWAYS_DISCOVERABLE). See https://developers.homebridge.io/#/characteristic/SleepDiscoveryMode
* **Target Media State**: The set-top box target media state, follows current media state. See https://developers.homebridge.io/#/characteristic/TargetMediaState

## Set: Controlling the TV or HT

### Controlling via the Accessory
In the Shortcuts app, search for **Control HomeName** then select **Set AccessoryName**
You can only control the items accessible through the Home app tile. Unfortunately, this is an Apple limitation. Hopefully Apple will improve Shortcut’s control in the future. Press and hold to adjust the accessory. Possible controllable items are:

* **Active**: Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active
* **Active Identifier**: The selected input, 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

### Controlling via the iOS Remote-Control
In the Shortcuts app, search for **Apple TV Remote** then select **Show Remote Control**. 

Running the action **Show remote control for Shortcut Input** (when Shortcut Input is empty) will open the remote control with the last used device selected. Instead of Shortcut input, you can also pass an empty variable.
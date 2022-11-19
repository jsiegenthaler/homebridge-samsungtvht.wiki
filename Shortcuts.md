The TV and HT state can be read and controlled in the iOS Shortcuts app and in the Home app. I have added as many characteristics as possible to 
provide for maximum flexibility. Please note that the descriptions below are written for iOS 15.6, older iOS version may have slightly different displayed text.

## Supported Shortcut Actions
The shortcut actions supported for a TV accessory are:

* Get the state of HomeName
* Control HomeName

Shortcut actions are part of the iOS operating system and are thus under the control of Apple. Only Apple can add more actions.

To see the available actions, search for **Home** in the Shortcuts app or the Home app. Select the desired action from the displayed list to use it.


## Action: Get the state of HomeName (Reading the TV or HT state)
Displays initially as **Get Accessory State**. Tap on `Accessory State` to select the desired accessory, then select on the displayed characteristic to select the desired characteristic. Supported accessory characteristics for the TV or HT are:

### Characteristic States currently supported by the samsungtvht Plugin:
#### Active
Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active

#### Configured Name
The accessory name. See https://developers.homebridge.io/#/characteristic/ConfiguredName

#### Name
The accessory name as at last restart of Homebridge. See https://developers.homebridge.io/#/characteristic/Name

#### Power Mode Selection
Menu command sent by the accessory. For control only. If Shortcuts tries to get the state of this characteristic then the error `Operation is not supported` is displayed. See https://developers.homebridge.io/#/characteristic/PowerModeSelection

#### Remote Key
Remote control keys sent by the Apple TV Remote. For control only. If Shortcuts tries to get the state of this characteristic then the error `Operation is not supported` is displayed. See https://developers.homebridge.io/#/characteristic/RemoteKey

#### Sleep Discovery Mode
Always 1 (ALWAYS_DISCOVERABLE). See https://developers.homebridge.io/#/characteristic/SleepDiscoveryMode

### Characteristic States currently not supported by the samsungtvht Plugin:
These characteristics cannot be supported as the plugin has no ability to read the status of the TV or home theater. the characteristics always return default values.

#### Active Identifier
The selected channel, 0 is the first in the list, 1 the next, and so on. Always returns 0. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier 

#### Closed Captions
The closed captions state, either 0 (DISABLED) or 1 (ENABLED). Always returns 0. See https://developers.homebridge.io/#/characteristic/ClosedCaptions

#### Current Media State
The accessory current media state, either 0 (PLAY), 1 (PAUSE), 2 (STOP) or 4 (LOADING). Always returns 0. See https://developers.homebridge.io/#/characteristic/CurrentMediaState

#### Picture Mode
The accessory picture mode, Always returns 1 (STANDARD). See https://developers.homebridge.io/#/characteristic/PictureMode

#### Target Media State
The accessory target media state, follows current media state. Always returns 0. See https://developers.homebridge.io/#/characteristic/TargetMediaState

## Action: Control HomeName (Controlling the TV or HT)
Displays initially as **Set Scenes and Accessories**. Tap on `Scenes and Accessories` to select the desired accessory.

You can only control the items accessible through the Home app accessory tile. Unfortunately, this is an Apple limitation. Hopefully Apple will improve Shortcut’s control in the future. Press and hold to adjust the accessory. 

Supported accessory control capabilities for the TV or HT are:

#### Active
The power button. Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active

#### Active Identifier
The channel list (also known as input list). In the channel list, the Active Identifier 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

Note that you can send any key code from the Input list, so feel free to be creative and configure key codes such as KEY_MUTE, KEY_VOLUP, KEY_VOLDOWN as inputs. See the Wiki [Siri](Siri) page for more creative information on how to control your TV or HT using scenes.

## Action: Show Remote Control (part of Apple TV Remote)
The Samsung TV or HT can also be controlled by the iOS Remote Control. 
In the Shortcuts app, search for **Apple TV Remote** then select **Show Remote Control**. 

Running the action **Show remote control for (Apple TV)** will open the iOS remote control. `Apple TV` is shown to indicate you should select an Apple TV, but you do not have to. Leave the Apple TV input empty, or pass an empty Magic Variable to open the remote control with the last used device selected.

NOTE: was working in iOS 14, appears to be broken in iOS 15. When running **Show remote control for (Apple TV)** with no Apple TV selected, an error is displayed: "Could Not Run Show Remote Control - An unknown error occured"
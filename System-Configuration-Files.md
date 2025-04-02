# Overview
The system config is where you define the layout of your GUI, along with the microservice calls to devices that each GUI element should trigger. 

When a frontend client loads, it requests its JSON configuration from an orchestrator. The orchestrator pulls system config files from the config repo, interprets the microservice calls (see Configuring microservices) and converts them into values representing the state of each device. Then it sends the updated JSON to the frontend, which renders the view and reflects the state of the devices.

When an end user touches a control on the GUI, the frontend sends the orchestrator a snippet of the config JSON to identify which control was pressed (so the orchestrator knows which microservices to call) and an updated value to set the device to.

# Configuring microservices
The orchestrator looks for specific keys in the config that define HTTP requests to microservices: `get` and `get_process` tell the orchestrator how to query and interpret the current state of a device, and `set` and `set_process` tell it how to update the state with a new value.

The orchestrator passes device state data from microservices to frontend clients, which reflect that state in the user interface. 
Most GUI elements are binary, with either a True or False state, with the exception (so far) of volume controls, which take a decibel value and convert it to a number from 0-100 on a slider.

`get`:  An array of microservice endpoints (URL strings). The orchestrator makes a GET request to each endpoint and caches the return value. Many GUI controls have a one to one relationship with a piece of hardware and only require a single GET to determine their state, but the array allows the flexibility to configure a GUI element that reflects the state of multiple devices eg. a camera preset button that checks the position of multiple cameras.

`get_process`: For endpoints that don't return a True or False value, `get_process` tells the orchestrator how to translate their response(s) into True or False. For example, a videoroute endpoint might return a number "1" to signify that the display is set to input 1. If the `get` for a button calls that endpoint and `get_process` contains "1", the button will be True.

`set`: An array of objects. Each object represents a PUT or POST and requires these attributes:
- `driver`: URL to make HTTP request to
- `method`: HTTP method to use (usually PUT, depends on microservice)
- `body`: (string) payload for the PUT or POST
- `headers`: array of strings (http headers eg. "content-type: application/json")

`set_process`: An object that can transform data before sending it to the PUT or POST. One common use case is to translate the volume slider position into a value from 0-100 that is sent to a microservice endpoint. Another common use is to declare variables that are different depending on the state of the button. For example, if a mute button is being set to True, `set_process` will declare a variable that is set to "true", and if the button is being set to False, it will declare a variable with the value "false". That variable can then be used in a `set` object above.

A simple microservice configuration
```
"value": {
  "set": [
    {
      "driver": "ghcr.io/dartmouth-openav/microservice-kramer-switcher:production_raspi64/test-video-switcher.openav.dartmouth.edu/videoroute/3",
      "method": "PUT",
      "body": "2",
      "headers": [
        "content-type: application/json"
      ]
    }
  ],
  "set_process": "",
  "get": [
    "ghcr.io/dartmouth-openav/microservice-kramer-switcher:production_raspi64/test-video-switcher.openav.dartmouth.edu/videoroute/3"
  ],
  "get_process": [
    "2"
  ]
},
```

# Configuring the GUI
The frontend web app relies on specific keys and values to draw the interface. There are two top level config sections that the frontend parses: 
- `control_sets`: Define your main or default controls here (what should always show up on page load)
- `modals`: This is where you define pages of advanced control sets that should only display on user request (see `modal_launcher` control type)

An interface is made up of "controls" that are grouped into "control sets". The top level "control_sets" should be an object with each attribute representing a control set. In the below example there are two control sets defined, "projector" and "audio". The ids of the control sets can be anything but they must be unique.

Each control set object accepts the following attributes:
- `name`: [required] Text label for the control set
- `icon`: [optional] Text id of one of the available icons
- `controls`: [required] Object with attributes representing individual controls. See below for how to configure each control type.

In the example GUI below, control sets are marked with a red outline, name is in blue, icon is in yellow, and controls are in green.

![frontend_glossary_control_set](https://github.com/user-attachments/assets/8b820e00-15db-4270-93e9-14d3169d52c8)

An abbreviated GUI configuration would look like this:
```
{
  "system_name": "Test System",
  "control_sets": {
    "projector": {
      "name": "Projector",
      "controls": {
        "power": {
          "type": "power", 
          ...
        },
        "pause": {
          "type": "video_mute",
          "...
        }
      }
    },
    "audio": {
      "name": "Volume",
      "controls": {
        "volume": {
          "type": "volume",
           ...
        },
        "mute": {
          "type": "mute",
          ...
        }
      }
    }
  }
} 
```
## Configuring controls
An interface is made up of "controls" that are grouped into "control sets". Each control must have at least these properties:
- `value`: A set of microservice calls to get and set the state of the control (see Configuring Microservices)

- `type`: Must be one of:
  - `camera_preset_radio`
  - `display_source_radio`
  - `generic_toggle`
  - `modal_launcher`
  - `mute`
  - `power`
  - `radio`
  - `stateless_mute`
  - `stateless_volume`
  - `video_mute`
  - `volume`


Some control types require or accept other properties:
- `power`:
  - `warmup_timer`: Seconds allowed for projector warmup/cooldown after power event
  - `channel`: id to apply to controls that should have linked behavior (eg. video power, pause and input buttons)

- `radio`, `display_source_radio`, `camera_preset_radio`:
  - `channel`: id to apply to controls that should have linked behavior (eg. video power, pause and input buttons)
  - `default_option`: Must match one of the keys in options, or the special value 'last_selected'
If set to special value 'last_selected', channel power on will default to the currently selected input. This doesn't work for displays that don't maintain input selection when power is off (eg. Sony Bravia)
  - `options`: Even though the frontend treats radio control types as a single control, the options need to be defined separately with their own microservice calls. The `options` property of the radio control should be an object with unique keys for each option. Each option then requires the attributes:
    - `name`: [required] The text label
    - `icon`: [optional] id of the icon to display. Available icons are:
      - appletv, autotracking, camera, document-camera, gears, hdmi, imac, laptop, lcs, mic, mirror-main, privacy, share-screen, solstice, speaker, usb-c, vga, and voice-lift
    - `value`: [required] A set of microservice calls to get and set the state of the control (see Configuring Microservices)

- `mute` and `volume`: 
  - `channel`: id to apply to controls that should have linked behavior (eg. mute and volume for the same audio output)

- `modal_launcher`: This control type is different from all the others because it does not trigger any microservice calls, it just opens a modal window with a different group of control sets. A `modal_launcher` control does not need a `value` defined. It accepts the following properties:
  - `type`: [required] This would be 'modal_launcher'
  - `name`: [required] The text label for the button
  - `modal`: [required] id of the modal this button should open. Must match the id of one of the modals defined in the top-level 'modals' section

# Custom Modals
In this documentation "modal" refers to a view that is hidden by default but will appear when summoned by a button press. Just like the main view, a modal is made up of control sets that are made up of controls. The top level "modals" section of the config should be an object with each attribute representing an available modal view. In the config snippet below, we are defining two modal views: "camera_controls" and "advanced_audio". The ids of the modals can be anything but they must be unique.

Each modal definition accepts the following attributes:
- `name`: [required] Title for the whole view
- `timeout_timer`: [optional] How many minutes of inactivity to wait before the modal view disappears. Defaults to 5 minutes
- `control_sets`: [required] Configure the control sets for this view the same way you do the main control sets (see above)

A simplified modal config:
```
{
  "modals": {
    "camera_controls": {
      "name": "Camera Controls",
      "timeout_timer": "1",
      "control_sets": {
        "camera_presets": {...},
        "pan_tilt_zoom": {...}
      }
    },
    "advanced_audio": {
      "name": "Advanced Audio",
      "timeout_timer": "5",
      "control_sets": {
        "ceiling_mic_1": {...},
        "ceiling_mic_2": {...}
      }
    }
  }
}
```
In order for a user to be able to open a custom modal from the GUI, you must provide a "modal_launcher" type button in the main interface config (see above).

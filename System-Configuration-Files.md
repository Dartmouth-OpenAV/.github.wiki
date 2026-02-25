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
- `display_options`: [optional] Array of CSS class names to apply to the control set container for custom styling. Common values include:
  - `half-width`: Constrains the control set to half the available width
  - `justify-content`: Centers the controls horizontally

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
- `type`: Must be one of:
  - `camera_preset_radio`: Radio button control for camera presets with linked behavior
  - `camera_zoom`: Camera zoom control with directional buttons
  - `display_source_radio`: Radio button control for display input selection with linked behavior
  - `generic_toggle`: Simple on/off toggle button with icon and name
  - `input_select`: Alias for `display_source_radio`
  - `modal_launcher`: Opens a modal dialog (does not require `value`)
  - `mute`: Audio mute button with state
  - `pan_tilt`: Pan/tilt camera control with directional buttons
  - `power`: Power button with optional warmup/cooldown timer
  - `radio`: Generic radio button control without linked behavior
  - `slider`: Alias for `volume` type
  - `stateless_mute`: Mute button without persistent state (no value property needed)
  - `stateless_volume`: Volume control buttons without persistent state (no value property needed)
  - `video_mute`: Video pause/mute button with state
  - `volume`: Audio volume slider control (0-100 range)

Common control properties:
- `value`: [required for stateful controls] A set of microservice calls to get and set the state of the control (see Configuring Microservices). Not required for `modal_launcher` or `stateless_*` types.
- `name`: [optional] Text label displayed for the control
- `icon`: [optional] Icon identifier to display with the control. Available icons include: appletv, autotracking, camera, document-camera, gears, hdmi, imac, laptop, lcs, mic, mirror-main, privacy, share-screen, solstice, speaker, usb-c, vga, voice-lift, zoom, and others
- `channel`: [optional] String identifier for linking related controls. Controls sharing the same channel ID exhibit linked behavior—for example, a power button and its associated input selector and video mute button should all share the same channel. When power is toggled, linked inputs and video mute controls are automatically updated.
- `module_hooks`: [optional] Array of strings for custom module integration. Each string gets prepended with "data-" and added as a data attribute to the control element in the DOM, allowing custom JavaScript modules to find and attach listeners to the control.

Control type-specific properties:
- `power`:
  - `warmup_timer`: [optional] Seconds allowed for projector warmup/cooldown after power event. Displays a progress bar during this time.
  - `channel`: [optional] Channel ID for linking related display controls (input selector, video mute)
  - `channel_name`: [optional] Display-friendly name for this channel (shown in UI when warmup is in progress)

- `radio`, `display_source_radio`, `camera_preset_radio`, `input_select`:
  - `channel`: [optional] Channel ID for linking related controls (power buttons, video mute)
  - `default_option`: [optional] Must match one of the keys in options, or the special value 'last_selected'. If set to 'last_selected', channel power on will default to the currently selected input. This doesn't work for displays that don't maintain input selection when power is off (e.g. Sony Bravia).
  - `options`: [required] Object with unique keys for each radio option. Each option requires:
    - `name`: [required] The text label for this option
    - `icon`: [optional] Icon identifier to display. Available icons: appletv, autotracking, camera, document-camera, gears, hdmi, imac, laptop, lcs, mic, mirror-main, privacy, share-screen, solstice, speaker, usb-c, vga, voice-lift, zoom
    - `value`: [required] Microservice configuration for this option (see Configuring Microservices)
    - `module_hooks`: [optional] Array of strings for module integration on this specific option

- `mute`, `volume`, `slider`, and `stateless_volume`:
  - `channel`: [optional] Channel ID for linking related audio controls (e.g. mute and volume for the same output). When linked, the mute button automatically disables the volume slider and updates it visually.

- `pan_tilt`:
  - `name`: [required] Label for the pan/tilt control

- `camera_zoom`:
  - `name`: [required] Label for the zoom control

- `generic_toggle`:
  - `name`: [required] Text label for the button
  - `icon`: [optional] Icon identifier to display

- `stateless_mute` and `stateless_volume`:
  - These controls do not maintain state and trigger immediate actions without persistent state tracking. They do not require a `value` property.

- `modal_launcher`:
  - `name`: [required] Text label for the button
  - `modal`: [required] ID of the modal to open. Must match an ID in the top-level `modals` section.
  - `icon`: [optional] Icon identifier to display
  - This control type does not trigger microservices and does not require a `value` property.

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

# Top-Level Configuration Properties

In addition to `control_sets` and `modals`, the root config object may contain the following properties:

## Required Properties
- `system_name`: [required] Display name for the system shown in the interface header

## Optional Frontend Properties
- `maintenance_mode`: [optional] Boolean. When `true`, displays a maintenance banner in the UI
- `recording`: [optional] Object with recording status configuration:
  - `status`: Contains `get` and `get_process` to fetch current recording state
- `url`: [optional] URL where this system configuration is hosted

## Optional Hardware and Microservice Properties
- `backup_orchestrators`: [optional] Array of backup orchestrator URLs to failover to if the primary fails
- `config_hash`: [optional] Hash value for config versioning (typically `"${config_hash}"` template variable)
- `omit_top_level_sections_from_state`: [optional] Array of section names to exclude from state polling responses
- `hardware`: [optional] Array of hardware device definitions for monitoring and management (includes network info, health checks, etc.)
- `tags`: [optional] Array of string tags for categorizing or filtering the system

## Optional Feature Integrations
- `zoom_room`: [optional] Configuration object for Zoom Room integration including:
  - `connection_state`: Zoom connection status
  - `paired`: Zoom pairing status
  - `meeting`: Current meeting info
  - `join`: Meeting join configuration
  - `leave`: Meeting leave configuration
  - `microphone_muted`: Zoom mic mute state
  - `video_muted`: Zoom video mute state
  - `sharing_key`: Zoom sharing key
  - `pairing_code`: Zoom pairing code
  - `suggested_meeting`: Next suggested meeting

- `environment_sensing`: [optional] Configuration for detecting room occupancy and time-based automation:
  - `time_avoidance`: Occupancy detection with time windows
  - `ui_interactions`: Track UI usage for activity detection

- `play_sound`: [optional] Object defining sound effects and announcements:
  - `recording_in_progress`: Sound to play when recording starts
  - `recording_stopped`: Sound to play when recording stops
  - `text_to_speech`: Text-to-speech configuration

# Configuring Custom Modules using module_hooks

The frontend supports extending functionality through custom JavaScript modules that you can use by adding a `module_hooks` attribute to your control configuration. Each optional module expects specific tag(s) on controls in the GUI; see the documentation for each option in the Available Modules section below.

### Example: Module Hook Configuration

A control configured like this:
```json
{
  "type": "display_source_radio",
  "name": "Display Input",
  "options" : {
    "zoom_input" : {
      ...
      "module_hooks": ["zoom-meeting-prompt"]
    }
  }
}
```


##  Available Modules

### Zoom Room Integration
This module provides Zoom Room SDK integration including:
- Meeting join/leave functionality with modal dialogs
- Meeting status banner with visual feedback
- Audio/video mute warnings
- Sharing key display
- Automatic meeting departure on power-off
- Smart input selection between multiple Zoom inputs (e.g., Meeting vs. Share Screen)
- Pairing code display

**Configuration Requirements:**

1. Add `zoom_room` section with meeting/presence data to config (see Configuring Microservices below)
2. Add `module_hooks` to display source radio options that should trigger the meeting join prompt:

```json
{
  "type": "display_source_radio",
  "channel": "display_output",
  "default_option": "laptop",
  "options": {
    "laptop": {
      "name": "HDMI",
      "icon": "hdmi",
      "value": { ... }
    },
    "zoom": {
      "name": "Zoom",
      "icon": "zoom",
      "module_hooks": ["zoom-meeting-prompt"],
      "value": { ... }
    },
    "share_screen": {
      "name": "Share Screen",
      "icon": "share-screen",
      "module_hooks": ["zoom-share-prompt"],
      "value": { ... }
    }
  }
}
```

**Module Hooks Used:**
- `zoom-meeting-prompt`: Attached to a display input option to trigger the Zoom meeting join modal when selected
- `zoom-share-prompt`: Attached to a display input option to trigger the Zoom share screen modal when selected


### Camera Integration Module

This module automatically manages camera presets based on display selection and power state:
- Switches camera to `camera-zoom-true` preset when Zoom is selected
- Switches camera to `camera-zoom-false` preset when all powered displays are off
- Prevents preset changes when displays are powered off

**Configuration Requirements:**

1. Create a camera preset radio control with distinct presets
2. Add `module_hooks` to presets you want the module to manage:
   - `camera-zoom-true`: Triggered when a Zoom input is selected
   - `camera-power-false`: Triggered when the last power button turns off

Example configuration:
```json
{
  "type": "camera_preset_radio",
  "channel": "camera_main",
  "options": {
    "podium": {
      "name": "Front of Room",
      "icon": "camera",
      "module_hooks": ["camera-zoom-true"],
      "value": { ... }
    },
    "privacy": {
      "name": "Privacy Mode",
      "icon": "privacy",
      "module_hooks": ["camera-power-false"],
      "value": { ... }
    }
  }
}
```

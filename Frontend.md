# Overview
End users interact with an OpenAV system through a web app that can run on any client. 

The user interface of an OpenAV system is config-driven. The frontend app requests a system config from an Orchestrator and renders the controls defined in the config on the fly (client side).

An interface is made up of "controls" that are grouped into "control sets". In the example GUI below, control sets are marked with a blue dashed outline and controls are outlined and labeled in green.
![frontend_glossary_1](https://github.com/user-attachments/assets/7181f38a-175c-42ee-ad56-94be56819642)

# Available controls
The OpenAV frontend renders controls based on their type (see Configuration). Note that the microservice call(s) that the control triggers are _not_ based on its type -- they must be configured. In other words, one button of type "power" may call a completely different set of microservice routines on the backend from a different button of type "power" although they both _look_ and behave the same way to the end user. 

The frontend supports the following control types:
## Generic Toggle
Toggle buttons are controls that can be in one of two states, active (True) or inactive (False). The icon and label of a generic_toggle type control must be provided in the config.  

**Inactive (False):**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Active (True):**

<img width="170" alt="generic_toggle" src="https://github.com/user-attachments/assets/33583a9a-5d34-4b3f-ba76-bdd9a09be66e" />
<img width="174" alt="generic_toggle_active" src="https://github.com/user-attachments/assets/3af7deaf-5cb5-49ee-aed0-9f0ff41a5643" />

## Power
The power type control is based on the generic toggle but with additional special behavior. Power buttons get a default icon and label (a custom label may be configured) and can optionally trigger a warmup/cooldown timer for projectors. Power buttons can also be configured to interact with display source radios and video mute buttons (see [Linked Controls](#linked-controls))

<img width="177" alt="power" src="https://github.com/user-attachments/assets/1616f29e-c447-4584-8aba-2ef831fbc165" />
<img width="174" alt="power_active" src="https://github.com/user-attachments/assets/9097c783-de51-4597-85cc-c3c7cebb4037" />

## Radio and Display Source Radio
Each option in a radio control is styled like a generic toggle button, with two possible states. The display source radio is based on the generic radio type control but allows extra configuration to support linked display source select, power, and video mute buttons (see [Linked Controls](#linked-controls)). You can configure a `default_option` for a radio control, to be used by a linked power button.

<img width="530" alt="display_source_radio_active" src="https://github.com/user-attachments/assets/23449507-888b-4aa6-a676-f8a37bcaedd1" />

## Video Mute
The video mute control type is based on the generic toggle, with additional special behavior. The video mute button has a default icon and label which both switch depending on state. It can also be configured to interact with power or display_source_radio controls (see [Linked Controls](#linked-controls)).

<img width="170" alt="video_mute" src="https://github.com/user-attachments/assets/2c03ab80-fa4d-4c97-a286-1b83f3bb0a42" />
<img width="172" alt="video_mute_active" src="https://github.com/user-attachments/assets/4ac946fd-2f3b-446b-99f4-d5dcb1a83829" />

## Volume
The volume control type is rendered as a horizontal slider. It is stateful and expects a value between 0 and 100. A volume control can be configured to reflect the state of a mute control, so that the slider displays as gray or "inactive" when the channel is muted (see [Linked Controls](#linked-controls)).

<img width="414" alt="volume" src="https://github.com/user-attachments/assets/7af6feba-889e-4caf-bc76-b8f7a80143a8" />

## Mute (audio)
The mute type control is stateful but not based on the generic_toggle. Mute buttons are rendered smaller, with no label, and with a default icon which switches depending on state. Following common UX convention, the mute button state is reflected differently from a generic toggle: when mute is active (True) the button is grey and when mute is inactive (False) the button is highlighted.
Mute controls can be configured to be linked to a volume control (see [Linked Controls](#linked-controls)).

**Inactive (False):**&nbsp;&nbsp;&nbsp;&nbsp;**Active (True):**

<img width="126" alt="mute" src="https://github.com/user-attachments/assets/5abb646a-ca7d-47a3-aae2-79621ec1eb6d" />
<img width="127" alt="mute_active" src="https://github.com/user-attachments/assets/de7e2011-e880-47c0-b816-c4abbe5162ee" />

## Stateless Volume
A stateless volume control is rendered as two small buttons, a "minus" and a "plus", intended to be used like a television remote volume control. The buttons will highlight briefly when the user presses.

<img width="258" alt="stateless_volume" src="https://github.com/user-attachments/assets/519989af-e530-4dcb-bec2-b4dbfae3cb44" />

## Stateless Mute
A stateless mute control is rendered the same way as an active mute (grey with a slash through the speaker icon). It highlights briefly when the user presses but does not reflect the state of the system. This control type should only be used for devices that do not support stateful mute.

<img width="127" alt="mute_active" src="https://github.com/user-attachments/assets/21c75e17-1c21-4a97-8b21-8a0daae5d9fb" />

## Modal Launcher
A "modal launcher" button is rendered in the full square format of the toggle button but it does not accept an icon, only a label. It is the only control type that does not trigger a request to the orchestrator. The frontend expects this control type to be configured to point to the id of a modal window (see [Modals](#modals) and Configuration).

<img width="170" alt="modal_launcher" src="https://github.com/user-attachments/assets/45041561-0cd8-461d-88d8-eb089f0c4eac" />

# Features

## Video Power On and Shutdown
Power controls have a few special behaviors which differ depending on whether they are being toggled on (power on) or toggled off (shutdown). Power controls also allow a couple of linked behaviors as described in Linked Controls.

### Shutdown confirmation 
When a power button is toggled off, the frontend will **not** immediately send a request to the orchestrator as with other controls; instead a confirmation modal will appear with a 60 second countdown to allow cancellation before making the call to the orchestrator.

<img width="923" alt="shutdown_confirmation" src="https://github.com/user-attachments/assets/32ac4af8-0bb3-42f1-b8e7-16415a8e3a89" />

### Warmup/Cooldown timeout
For projectors that are sensitive to being powered on/off too quickly, you can configure a timeout period on a power control that will block subsequent presses after a power on/off request. The frontend will display a progress bar while presses are blocked:

<img width="904" alt="timer_warmup" src="https://github.com/user-attachments/assets/ddae1ba6-b2a8-4c4d-820e-fbda7ccdbe8c" />
<img width="901" alt="timer_cooldown" src="https://github.com/user-attachments/assets/0d31096b-252c-44f8-8c9e-29915b847b68" />

## Linked Controls <a name="linked-controls"></a>
Use the `channel` attribute (see Configuration) and set it to a shared value to use any of these available linked actions:

### Volume and Mute
You may configure a volume slider to reflect the state of a mute button, eg. turn gray when mute is activated, which is recommended as a common UX convention. Recommended layout for linked mute and volume controls:

<img width="547" alt="linked_audio_muted" src="https://github.com/user-attachments/assets/8b33383b-0ac6-4041-9da5-44ab8b633633" />
<img width="548" alt="linked_audio_active" src="https://github.com/user-attachments/assets/6dff2cc8-6b09-4672-8737-e8aa42ee6395" />

### Power, Display Source Radio, and Video Mute
On "power on", the frontend:
- checks for linked display source radios and attempts to set the radio to its default option
- checks for linked video mute controls, unhides them, and attempts to set them to False

On shutdown, the frontend:
- hides any linked video mute controls
- checks for linked display source radios and styles the selected option as inactive (so that it appears no option is selected)

On display source radio selection, the frontend checks for linked power controls and requests a power on if the power state is False.


## Modals <a name="modals"></a>
The OpenAV interface is simple by design, so it may be hard to fit all the controls for a complex room into a single interface. Or you may want an "advanced" controls page separate from the main view. OpenAV allows you to configure "modal" views to accomplish these advanced UX tasks.

Just as with the main view, a modal view is made up of control sets which are made up of controls, but a modal view will have its own page header and a back button to return to the main view. By default modals will timeout and close after 1 minute, but you can configure different idle times.

For an end user to open the modal, you must provide a "modal_launcher" type control somewhere in the main view.

**Modal launcher example:**

![modal_demo_1](https://github.com/user-attachments/assets/6f432e01-f959-4396-ad1a-36fa9269438d)

**Modal view example:**

![modal_demo_2](https://github.com/user-attachments/assets/c4790d7b-b23c-4805-80e4-8ec9278fecaf)


# Running a frontend container
See [frontend-web](https://github.com/Dartmouth-OpenAV/frontend-web)


# Creating Your Own Custom Modules

Custom modules follow this pattern:

```javascript
// Import dependencies
import { registerStateChangeEvent } from "../../js/utilities.js";
import { globals } from "../../js/globals.js";

function initializeMyModule() {
  // Query for elements with your custom hooks
  document.querySelectorAll("[data-my-custom-hook]").forEach((element) => {
    // Attach event listeners
    element.addEventListener("click", handleClick);
    
    // Register for state change events
    registerStateChangeEvent(
      "my_event",
      element,
      [targetElement],
      callbackFunction
    );
  });
}

// Listen for UI ready event
window.addEventListener("ui_ready", initializeMyModule);
```

**Best Practices:**

1. **Use module_hooks for discovery**: Query for your custom data attributes rather than assuming specific DOM structure
2. **Listen to state change events**: Use `registerStateChangeEvent` to coordinate behavior with other controls
3. **Avoid hardcoded selectors**: Use channel IDs and data attributes to find linked controls
4. **Clean up listeners**: Remove event listeners when modals close or states change
5. **Check globals state**: Use `globals.getState()` to access current device state
6. **Use caution with timing**: Add small delays (`sleep()`) when coordinating rapid state changes if needed
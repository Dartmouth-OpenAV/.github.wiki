# Overview
End users interact with an OpenAV system through a web app that can run on any client. 

The user interface of an OpenAV system is config-driven. The frontend app requests a system config from an Orchestrator and renders the controls defined in the config on the fly (client side).

An interface is made up of "controls" that are grouped into "control sets". In the example GUI below, control sets are marked with a blue dashed outline and controls are outlined and labeled in green.

![frontend_glossary_1](https://github.com/user-attachments/assets/b5d50269-45cc-4c0a-a244-ff2b2a356aeb)

# Available controls
The OpenAV frontend renders controls based on their type (see Configuration). Note that the microservice call(s) that the control triggers are _not_ based on its type -- they must be configured. In other words, one button of type "power" may call a completely different set of microservice routines on the backend from a different button of type "power" although they both _look_ and behave the same way to the end user. 

The frontend supports the following control types:
## Generic Toggle
Toggle buttons are controls that can be in one of two states, active (True) or inactive (False). The icon and label of a generic_toggle type control must be provided in the config.  

**Inactive (False):**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Active (True):**

<img width="170" alt="generic_toggle" src="https://github.com/user-attachments/assets/86f499f8-446f-417b-90fc-b252562bfb1f" />
<img width="174" alt="generic_toggle_active" src="https://github.com/user-attachments/assets/27e1176e-aee6-447c-b7d4-1be3a1e0bbfb" />


## Power
The power type control is based on the generic toggle but with additional special behavior. Power buttons get a default icon and label (a custom label may be configured) and can optionally trigger a warmup/cooldown timer for projectors. Power buttons can also be configured to interact with display source radios and video mute buttons (see [Linked Controls](#linked-controls))

<img width="177" alt="power" src="https://github.com/user-attachments/assets/ca859b70-c58e-4151-a25f-382eaf4df671" />
<img width="174" alt="power_active" src="https://github.com/user-attachments/assets/ec87a7d4-efe9-48c9-b137-90efa825a766" />


## Radio and Display Source Radio
Each option in a radio control is styled like a generic toggle button, with two possible states. The display source radio is based on the generic radio type control but allows extra configuration to support linked display source select, power, and video mute buttons (see [Linked Controls](#linked-controls)). You can configure a `default_option` for a radio control, to be used by a linked power button.

<img width="530" alt="display_source_radio_active" src="https://github.com/user-attachments/assets/f0fab153-b2a9-4905-b7fb-d9bcf02ef3ea" /> 

## Video Mute
The video mute control type is based on the generic toggle, with additional special behavior. The video mute button has a default icon and label which both switch depending on state. It can also be configured to interact with power or display_source_radio controls (see [Linked Controls](#linked-controls)).

<img width="170" alt="video_mute" src="https://github.com/user-attachments/assets/54770b9c-8f12-4386-8eb2-bcc45a02fffe" />
<img width="172" alt="video_mute_active" src="https://github.com/user-attachments/assets/6400fc77-f91c-4e8e-9668-5d895d9e31f1" />


## Volume
The volume control type is rendered as a horizontal slider. It is stateful and expects a value between 0 and 100. A volume control can be configured to reflect the state of a mute control, so that the slider displays as gray or "inactive" when the channel is muted (see [Linked Controls](#linked-controls)).

<img width="414" alt="volume" src="https://github.com/user-attachments/assets/5d1a7bfd-8cc9-40dc-839c-ef1a72b31459" />

## Mute (audio)
The mute type control is stateful but not based on the generic_toggle. Mute buttons are rendered smaller, with no label, and with a default icon which switches depending on state. Following common UX convention, the mute button state is reflected differently from a generic toggle: when mute is active (True) the button is grey and when mute is inactive (False) the button is highlighted.
Mute controls can be configured to be linked to a volume control (see [Linked Controls](#linked-controls)).

**Inactive (False):**&nbsp;&nbsp;&nbsp;&nbsp;**Active (True):**

<img width="126" alt="mute" src="https://github.com/user-attachments/assets/57444c1e-c1d8-4c2d-affd-559da306f433" />
<img width="127" alt="mute_active" src="https://github.com/user-attachments/assets/1c5d0dfe-8195-4997-a71f-da699a80644b" />


## Stateless Volume
A stateless volume control is rendered as two small buttons, a "minus" and a "plus", intended to be used like a television remote volume control. The buttons will highlight briefly when the user presses.

<img width="258" alt="stateless_volume" src="https://github.com/user-attachments/assets/4551e3d7-5e80-497b-b8e8-5b9281e331f7" />

## Stateless Mute
A stateless mute control is rendered the same way as an active mute (grey with a slash through the speaker icon). It highlights briefly when the user presses but does not reflect the state of the system. This control type should only be used for devices that do not support stateful mute.

<img width="127" alt="mute_active" src="https://github.com/user-attachments/assets/8142d046-3d9e-410a-ad16-a08a4f33ba95" />


## Modal Launcher
A "modal launcher" button is rendered in the full square format of the toggle button but it does not accept an icon, only a label. It is the only control type that does not trigger a request to the orchestrator. The frontend expects this control type to be configured to point to the id of a modal window (see [Modals](#modals) and Configuration).

<img width="170" alt="modal_launcher" src="https://github.com/user-attachments/assets/44f711b4-09e0-4c98-91c8-b12677577b11" />




# Features

## Video Power On and Shutdown
Power controls have a few special behaviors which differ depending on whether they are being toggled on (power on) or toggled off (shutdown). Power controls also allow a couple of linked behaviors as described in Linked Controls.

### Shutdown confirmation 
When a power button is toggled off, the frontend will **not** immediately send a request to the orchestrator as with other controls; instead a confirmation modal will appear with a 60 second countdown to allow cancellation before making the call to the orchestrator.

<img width="923" alt="shutdown_confirmation" src="https://github.com/user-attachments/assets/65d18b74-971d-4f50-ba73-6ec3485376b4" />


### Warmup/Cooldown timeout
For projectors that are sensitive to being powered on/off too quickly, you can configure a timeout period on a power control that will block subsequent presses after a power on/off request. The frontend will display a progress bar while presses are blocked:

<img width="904" alt="timer_warmup" src="https://github.com/user-attachments/assets/2f58f59a-1b3c-48d3-85c8-258f9c59b269" />
<img width="901" alt="timer_cooldown" src="https://github.com/user-attachments/assets/f5b873e2-3523-4674-8194-a5a6cd3bfa44" />



## Linked Controls <a name="linked-controls"></a>
Use the `channel` attribute (see Configuration) and set it to a shared value to use any of these available linked actions:

### Volume and Mute
You may configure a volume slider to reflect the state of a mute button, eg. turn gray when mute is activated, which is recommended as a common UX convention. Recommended layout for linked mute and volume controls:

<img width="547" alt="linked_audio_muted" src="https://github.com/user-attachments/assets/9652476d-ee7f-4b8d-a6e3-f12c5e87d4d6" />
<img width="548" alt="linked_audio_active" src="https://github.com/user-attachments/assets/82609505-ed72-4747-b3a8-1bbb5a90950b" />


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

![modal_demo_1](https://github.com/user-attachments/assets/271c1298-628e-48f3-b875-e812c8f9d48c)

**Modal view example:**

![modal_demo_2](https://github.com/user-attachments/assets/87b6513e-acf4-41c4-8a09-9c4548b5bf29)



# Running a frontend container
See [frontend-web](https://github.com/Dartmouth-OpenAV/frontend-web)
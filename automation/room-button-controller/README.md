# Room Button Controller

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Froom-button-controller%2Froom_button_controller.yaml)

Companion to the [Room Light State Machine](../room-light-state-machine/). It connects a physical
button or wall switch to a room: presses become room events, and the state machine does the rest.
One automation per button, no helpers needed.

| Press | Event sent | Effect in the Room Light State Machine |
|---|---|---|
| Short press | `room_manual_toggle` | Steps through the manual cycle (off -> stage 2 -> stage 3 -> stage 2 -> off) |
| Long press up | `room_auto_mode_enable` | Returns the room to automatic mode |
| Long press down | `room_auto_mode_enable` | Returns the room to automatic mode |

Every event carries `room: <Room Name>`, so only the matching room reacts.

## Setup
1. Set up the room with the **Room Light State Machine** and note its **Room Name** (e.g. `office`).
2. Create an automation from this blueprint:
   - **Button / Switch**: your Zigbee2MQTT device
   - **Room Name**: the same name as in step 1
   - **Short Press / Long Press Up / Long Press Down**: the action names your device sends
3. Press the button and watch the room's state helper change.

## Action names
The defaults match the second button (`_s2`) of multi-button Zigbee2MQTT devices such as Ubisys dimmers (D1)
and control units (C4). Pick `_s1`, `_s3` or `_s4` for another button, or type any action name: the
fields accept custom values, so devices that send e.g. `single` / `hold` work too.

Find your device's action names in Zigbee2MQTT -> your device -> *Exposes*, or watch its `action`
sensor in Home Assistant while pressing.

If your device has only one long press, set **Long Press Down** to the same value as **Long Press Up**.

## Inputs

| Input | Default | Notes |
|---|---|---|
| Button / Switch | - | Zigbee2MQTT (MQTT) device |
| Room Name | - | Must match the Room Light State Machine's Room Name |
| Short Press Action | `toggle_s2` | Sends `room_manual_toggle` |
| Long Press Up Action | `brightness_move_up_s2` | Sends `room_auto_mode_enable` |
| Long Press Down Action | `brightness_move_down_s2` | Sends `room_auto_mode_enable` |

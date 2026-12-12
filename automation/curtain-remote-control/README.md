# Curtain Control via Remote (Toggle & Scenes)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Fcurtain-remote-control%2Fmy_curtain_automation.yaml)

Control curtains or blinds from a single button on a Zigbee2MQTT remote. Positions are defined as **scenes**,
so it works with any cover integration, and the current position is tracked in an `input_select` helper.

## Behaviour

| Press | Current state | New state |
|---|---|---|
| Short press | anything except Closed | **Closed** |
| Short press | Closed | **Open** |
| Long press (up or down) | anything except Privacy | **Privacy** |
| Long press (up or down) | Privacy | **SemiPrivacy** |

So a short press toggles open/closed, and a long press switches between the two privacy positions.

## Setup

1. **Create four scenes** with your curtains in the positions you want: Open, Closed, Privacy and Semi-Privacy.
2. **Create a Dropdown helper** (`input_select`) with the options `Open`, `Closed`, `Privacy`, `SemiPrivacy`.
3. **Create an automation from the blueprint** and pick the remote, the helper and the four scenes.

## Inputs

| Input | Type | Notes |
|---|---|---|
| Remote Control | MQTT device | The remote that sends the button actions |
| Curtain State Helper | `input_select` | Tracks the current position |
| Close Scene | scene | Fully closed |
| Open Scene | scene | Fully open |
| Privacy Scene | scene | Privacy position |
| Semi-Privacy Scene | scene | Semi-privacy position |

## Remote compatibility

The blueprint listens to these Zigbee2MQTT device actions on the remote's **second button** (`_s2`):

| Action | Used for |
|---|---|
| `toggle_s2` | short press |
| `brightness_move_up_s2` | long press |
| `brightness_move_down_s2` | long press |

Remotes that report other action names (for example `single`/`hold`) need the triggers adjusted.
Check the action names in Zigbee2MQTT -> your device -> *Exposes*, or watch the `action` sensor while pressing.

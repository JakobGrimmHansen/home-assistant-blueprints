# Room Light State Machine

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Froom-light-state-machine%2Fmy_lights_automation.yaml)

One blueprint per room that handles motion lighting **and** manual control without the two fighting each other.
The room's state lives in an `input_select` helper, so the logic is predictable, visible on dashboards and easy to debug.

## Features
- Motion turns lights on, then dims them before turning off (a visual "still here?" warning)
- Lux-aware: only switches on when it is dark enough, and switches off when daylight gets bright enough
- Brightness % **or** scenes, with separate Daylight / Nightlight profiles driven by a schedule helper
- 3-step manual override (off -> stage 2 -> stage 3 -> stage 2 -> off) from any button, via events
- Optional safety timeout that hands a forgotten manual override back to automatic mode
- Per-state transition times and an optional common Off scene

## States

```mermaid
stateDiagram-v2
    [*] --> auto_off
    auto_off --> auto_on: motion (and lux below limit)
    auto_on --> auto_dimmed: no motion for "Time Before Auto Dimmed"
    auto_dimmed --> auto_on: motion
    auto_dimmed --> auto_off: "Time Before Auto Off" elapsed
    auto_on --> auto_off: high lux cut-off
    auto_dimmed --> auto_off: high lux cut-off

    auto_on --> manual_off: button
    auto_dimmed --> manual_off: button
    auto_off --> manual_step3: button
    manual_off --> manual_step2_climb: button
    manual_step2_climb --> manual_step3: button
    manual_step3 --> manual_step2_descend: button
    manual_step2_descend --> manual_off: button

    manual_off --> auto_off: override timeout (no motion)
    manual_step2_climb --> auto_off: override timeout
    manual_step3 --> auto_off: override timeout
    manual_step2_descend --> auto_off: override timeout
```

Not drawn: `room_manual_off_force` sends any state to `manual_off`, and `room_auto_mode_enable`
returns to `auto_on` (motion present) or `auto_off` (no motion).

## Setup

### 1. Create the state helper
*Settings -> Devices & services -> Helpers -> Create helper -> Dropdown*, e.g. `input_select.living_room_state`, with exactly these options:

```
auto_off
auto_on
auto_dimmed
manual_off
manual_step2_climb
manual_step3
manual_step2_descend
```

### 2. (Optional) Create a schedule helper
A *Schedule* helper that is **on** during the hours you want the Daylight profile. Off = Nightlight profile.

### 3. Create an automation from the blueprint
Pick a **Room Name** (e.g. `living_room`). Your buttons use this name to talk to the room.

### 4. Connect your buttons
The blueprint is hardware-independent: it listens for events, so any button, remote or dashboard can control it.
The easiest way is the companion [Room Button Controller](../room-button-controller/) blueprint:
one small automation per button, no YAML. Or fire the event yourself from any automation:

```yaml
action:
  - event: room_manual_toggle
    event_data:
      room: living_room
```

| Event | Effect |
|---|---|
| `room_manual_toggle` | Step through the manual cycle (see diagram) |
| `room_manual_off_force` | Go straight to `manual_off`, from any state |
| `room_auto_mode_enable` | Leave manual mode: `auto_on` if motion, otherwise `auto_off` |

## Inputs

| Group | Input | Default | Notes |
|---|---|---|---|
| Room | Room Name | - | Must match `room` in your events |
| Room | Room State Helper | - | The `input_select` from step 1 |
| Devices | Light Target | - | Lights/groups/areas; used when no Off scene is set |
| Devices | Motion Sensor or Group | - | `binary_sensor` or group; on = motion |
| Mode | Control Type | Brightness | Brightness % or Scene |
| Timers | Time Before Auto Dimmed | 300 s | No motion in `auto_on` -> `auto_dimmed` |
| Timers | Time Before Auto Off | 120 s | Time in `auto_dimmed` -> `auto_off` |
| Timers | Manual Override Timeout | 0 min | No motion for this long resets manual mode; 0 = off |
| Lux | Room Lux Sensor | - | Leave empty to disable all lux features |
| Lux | Activation Lux Limit | 0 | Motion only turns lights on below this; 0 = always |
| Lux | High Lux Limit | 0 | Above this (while auto on/dimmed) -> `auto_off`; 0 = off |
| Lux | High Lux Delay | 30 s | How long lux must stay above the limit |
| Brightness | Daylight Auto On / Dimmed | 100 % / 20 % | Used when the schedule is on (or disabled) |
| Brightness | Nightlight Auto On / Dimmed | 30 % / 5 % | Used when the schedule is off |
| Scenes | Daylight Bright / Dim, Nightlight Bright / Dim | - | Used when Control Type = Scene |
| Scenes | Off Scene | - | Optional common "everything off" scene |
| Manual | Stage 2 / Stage 3 Brightness | 40 % / 100 % | Or Stage 2 / Stage 3 Scene in Scene mode |
| Schedule | Enable Daylight/Nightlight Schedule | false | Turn on to use the schedule helper |
| Schedule | Daylight Schedule | - | `schedule` helper; on = Daylight |
| Transitions | Auto On / Auto Dimmed / Auto Off / Manual | 1 / 5 / 3 / 0.5 s | Per-state fade times |

## Tips
- Use a **binary sensor group** if a room has several motion sensors.
- Show the state helper on a dashboard while tuning: you can see exactly why the lights do what they do.
- The automation runs in `restart` mode, so a new trigger always wins over a running transition.

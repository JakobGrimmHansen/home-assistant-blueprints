# Home Assistant Blueprints

Automation blueprints I use in my own home, shared for anyone who finds them useful.
Each blueprint has its own folder with the YAML and a README describing setup and behaviour.

| Blueprint | What it does | Import |
|---|---|---|
| [Room Light State Machine](automation/room-light-state-machine/) | Motion lighting with dimming, lux awareness, day/night profiles and a 3-step manual override from any button | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Froom-light-state-machine%2Fmy_lights_automation.yaml) |
| [Room Button Controller](automation/room-button-controller/) | Companion to the light state machine: turns short and long presses on any Zigbee2MQTT button into room events | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Froom-button-controller%2Froom_button_controller.yaml) |
| [Curtain Control via Remote](automation/curtain-remote-control/) | Toggle curtains open/closed and switch privacy positions from a Zigbee remote, using scenes | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FJakobGrimmHansen%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Fcurtain-remote-control%2Fmy_curtain_automation.yaml) |

## Installing

**One click:** use the *Import* button above. It opens your Home Assistant and pre-fills the blueprint URL.

**Manually:** in Home Assistant go to *Settings -> Automations & scenes -> Blueprints -> Import blueprint*
and paste the GitHub URL of the blueprint's `.yaml` file.

## Updating

Each blueprint contains a `source_url` pointing back to this repo. To get the latest version, open
*Settings -> Automations & scenes -> Blueprints*, click the three dots next to the blueprint and choose
**Re-import blueprint**. Existing automations keep their settings.

## Repository layout

```
automation/
  room-light-state-machine/
    my_lights_automation.yaml   # the blueprint
    README.md
  room-button-controller/
    room_button_controller.yaml
    README.md
  curtain-remote-control/
    my_curtain_automation.yaml
    README.md
```

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/JakobGrimmHansen/home-assistant-blueprints/issues).

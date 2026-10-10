# water_heater control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal water_heater control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-water_heater.jpg)

**Minimal field JSON:**

```json
{
  "id": "water_heater",
  "type": "water_heater",
  "name": "Water heater"
}
```

**Full field JSON:**

```json
{
  "id": "water_heater",
  "type": "water_heater",
  "name": "Water heater",
  "default": {
    "temperature": 50,
    "current_temperature": null,
    "mode": "off"
  },
  "controls": [
    {
      "key": "temperature",
      "type": "slider",
      "label": "ui_101",
      "command": "temperature",
      "min": 30,
      "max": 80,
      "step": 1
    },
    {
      "key": "mode",
      "type": "select",
      "label": "ui_103",
      "command": "mode",
      "options": [
        "off",
        "eco",
        "electric",
        "performance",
        "heat_pump",
        "high_demand"
      ]
    }
  ],
  "ha": {
    "temperature_command_topic": "$command:temperature",
    "temperature_state_topic": "$state",
    "temperature_state_template": "{{ value_json.temperature }}",
    "current_temperature_topic": "$state",
    "current_temperature_template": "{{ value_json.current_temperature | default('', true) }}",
    "mode_command_topic": "$command:mode",
    "mode_state_topic": "$state",
    "mode_state_template": "{{ value_json.mode }}",
    "modes": [
      "off",
      "eco",
      "electric",
      "performance",
      "heat_pump",
      "high_demand"
    ],
    "min_temp": 30,
    "max_temp": 80,
    "temperature_unit": "C"
  }
}
```

**Properties in the full example:**

| Property | Required? | Meaning / default |
| --- | --- | --- |
| `id` | Required | Stable application key; unique across registered pages. |
| `type` | Required | Enabled field type. |
| `name` | Required title¹ | Display title; may be replaced by a nonempty `names` object. |
| `default` | **Optional** | Omit to use the built-in initial value. |
| `controls` | **Optional** | Omit to use the preset controls; supplying an array replaces them. |
| `ha` | **Optional** | Omit to use automatic HA discovery; supplied properties override defaults. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


The control uses a temperature dial (30–80 °C, step 1) and mode selector.
Its mode selector uses rounded buttons like Climate, and the current mode appears
inside the dial. Its dial uses solid dark orange in active modes and gray in `off` mode.

Its default is `{"temperature":50,"current_temperature":null,"mode":"off"}`.
Preset modes are `off`, `eco`, `electric`, `performance`, `heat_pump` and
`high_demand`. Commands use `_temperature` and `_mode`. The preset has no fan
control. Custom ranges require matching slider `controls` and HA
`min_temp`/`max_temp`; changing a top-level `min` alone is insufficient.

Climate displays the optional reported `action` inside the dial, for example
`heating`, `cooling`, `idle`, or `off`. Set it with `setAppConfigStateValue` as part of
the climate value; portal edits preserve it. Without an action, the portal shows
Off for off mode and Idle otherwise. Humidifier displays its current mode in the
same position. Standard action and mode names use the installed language catalog.

Dials can be dragged or operated with plus/minus and keyboard input. Current
measurements are shown as gray dots; missing measurements hide the dot. These
widgets display reported values and settings, not a thermostat algorithm.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

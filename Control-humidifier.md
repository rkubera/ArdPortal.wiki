# humidifier control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal humidifier control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-humidifier.jpg)

**Minimal field JSON:**

```json
{
  "id": "humidifier",
  "type": "humidifier",
  "name": "Humidifier"
}
```

**Full field JSON:**

```json
{
  "id": "humidifier",
  "type": "humidifier",
  "name": "Humidifier",
  "default": {
    "state": "OFF",
    "humidity": 50,
    "current_humidity": null,
    "mode": "normal"
  },
  "controls": [
    {
      "key": "state",
      "type": "switch",
      "label": "ui_111",
      "command": "",
      "on": "ON",
      "off": "OFF"
    },
    {
      "key": "humidity",
      "type": "slider",
      "label": "ui_129",
      "command": "humidity",
      "min": 0,
      "max": 100,
      "step": 1
    },
    {
      "key": "mode",
      "type": "select",
      "label": "ui_103",
      "command": "mode",
      "options": [
        "normal",
        "eco"
      ]
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "state_value_template": "{{ value_json.state }}",
    "target_humidity_command_topic": "$command:humidity",
    "target_humidity_state_topic": "$state",
    "target_humidity_state_template": "{{ value_json.humidity }}",
    "current_humidity_topic": "$state",
    "current_humidity_template": "{{ value_json.current_humidity | default('', true) }}",
    "mode_command_topic": "$command:mode",
    "mode_state_topic": "$state",
    "mode_state_template": "{{ value_json.mode }}",
    "modes": [
      "normal",
      "eco"
    ]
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


The control uses a circular humidity dial (0–100%, step 1), power toggle and
mode selector. Its modes use rounded buttons like Climate, with the current mode also shown
inside the dial. Its active arc uses solid dark blue while on and gray while off. Its default state is included in the definition below.

The preset modes are `normal` and `eco`. Power uses base-topic `ON`/`OFF`, target
humidity uses `_humidity`, and mode uses `_mode`. Publish a complete value from
code when reporting measured humidity. To change the humidity range or mode
list, replace the appropriate `controls` entries and matching `ha` properties;
top-level climate `modes`/`fan_modes` do not configure this descriptor.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

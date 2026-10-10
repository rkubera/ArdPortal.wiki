# fan control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal fan control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-fan.jpg)

**Minimal field JSON:**

```json
{
  "id": "fan",
  "type": "fan",
  "name": "Fan"
}
```

**Full field JSON:**

```json
{
  "id": "fan",
  "type": "fan",
  "name": "Fan",
  "default": {
    "state": "OFF",
    "percentage": 0,
    "oscillation": "oscillate_off",
    "direction": "forward"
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
      "key": "percentage",
      "type": "slider",
      "label": "ui_114",
      "command": "percentage",
      "min": 0,
      "max": 100,
      "step": 1
    },
    {
      "key": "oscillation",
      "type": "switch",
      "label": "ui_115",
      "command": "oscillation",
      "on": "oscillate_on",
      "off": "oscillate_off"
    },
    {
      "key": "direction",
      "type": "select",
      "label": "ui_116",
      "command": "direction",
      "options": [
        "forward",
        "reverse"
      ]
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "state_value_template": "{{ value_json.state }}",
    "percentage_command_topic": "$command:percentage",
    "percentage_state_topic": "$state",
    "percentage_value_template": "{{ value_json.percentage }}",
    "oscillation_command_topic": "$command:oscillation",
    "oscillation_state_topic": "$state",
    "oscillation_value_template": "{{ value_json.oscillation }}",
    "direction_command_topic": "$command:direction",
    "direction_state_topic": "$state",
    "direction_value_template": "{{ value_json.direction }}"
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


The control displays power, speed (0–100%), oscillation and direction. Its default state is included in the definition below.

Oscillation accepts `oscillate_on`/`oscillate_off`; direction accepts
`forward`/`reverse`. Power uses the base command topic with `ON`/`OFF`; numeric
speed uses `_percentage`, oscillation `_oscillation`, and direction `_direction`.
Changing speed does not automatically turn on the fan.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

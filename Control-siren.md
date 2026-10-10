# siren control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal siren control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-siren.jpg)

**Minimal field JSON:**

```json
{
  "id": "siren",
  "type": "siren",
  "name": "Siren"
}
```

**Full field JSON:**

```json
{
  "id": "siren",
  "type": "siren",
  "name": "Siren",
  "default": {
    "state": "OFF",
    "tone": "alarm",
    "duration": 10,
    "volume_level": 0.5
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
      "key": "tone",
      "type": "select",
      "label": "ui_130",
      "command": "",
      "options": [
        "alarm",
        "bell"
      ]
    },
    {
      "key": "duration",
      "type": "slider",
      "label": "ui_131",
      "command": "",
      "min": 1,
      "max": 300,
      "step": 1
    },
    {
      "key": "volume_level",
      "type": "slider",
      "label": "ui_132",
      "command": "",
      "min": 0,
      "max": 1,
      "step": 0.1
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "available_tones": [
      "alarm",
      "bell"
    ],
    "support_duration": true,
    "support_volume_set": true,
    "support_turn_on": true,
    "support_turn_off": true,
    "support_tones": true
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


The control provides power, tone, duration and volume controls. Its default state is included in the definition below.

Tones are `alarm`/`bell`; duration is 1–300 seconds in steps of 1; volume is 0–1
in steps of 0.1. Commands use JSON on the base topic, for example
`{"state":"ON","tone":"bell","duration":30,"volume_level":0.4}`. Partial JSON
commands preserve omitted properties. The library does not start a timer or
stop a physical siren after `duration`; implement that behavior in the application.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

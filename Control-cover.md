# cover control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal cover control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-cover.jpg)

**Minimal field JSON:**

```json
{
  "id": "cover",
  "type": "cover",
  "name": "Cover"
}
```

**Full field JSON:**

```json
{
  "id": "cover",
  "type": "cover",
  "name": "Cover",
  "default": {
    "state": "closed",
    "position": 0,
    "tilt": 0
  },
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_117",
      "command": "",
      "payload": "OPEN"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_118",
      "command": "",
      "payload": "CLOSE"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_119",
      "command": "",
      "payload": "STOP"
    },
    {
      "key": "position",
      "type": "slider",
      "label": "ui_120",
      "command": "position",
      "min": 0,
      "max": 100,
      "step": 1
    },
    {
      "key": "tilt",
      "type": "slider",
      "label": "ui_121",
      "command": "tilt",
      "min": 0,
      "max": 100,
      "step": 1
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "value_template": "{{ value_json.state }}",
    "position_topic": "$state",
    "position_template": "{{ value_json.position }}",
    "set_position_topic": "$command:position",
    "tilt_command_topic": "$command:tilt",
    "tilt_status_topic": "$state",
    "tilt_status_template": "{{ value_json.tilt }}"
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


The control provides Open, Close and Stop buttons plus position and tilt sliders,
both 0–100 in steps of 1. Its default state is
`{"state":"closed","position":0,"tilt":0}`. Action payloads are `OPEN`, `CLOSE`
and `STOP` on the base command topic; numeric position and tilt use `_position`
and `_tilt`. Report `open`, `opening`, `closed`, `closing` or `stopped` to highlight
the matching button. Action acceptance alone does not change reported position.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

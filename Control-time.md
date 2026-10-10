# time control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal time control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-time.jpg)

**Minimal field JSON:**

```json
{
  "id": "time",
  "type": "time",
  "name": "Time"
}
```

**Full field JSON:**

```json
{
  "id": "time",
  "type": "time",
  "name": "Time",
  "default": "00:00:00",
  "controls": [
    {
      "key": "",
      "type": "time",
      "label": "ui_049",
      "command": ""
    }
  ],
  "ha": {
    "state_topic": "$state",
    "command_topic": "$command"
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


**Default / example:** `"00:00:00"`

Editable time input. Stored state and MQTT payload use `HH:MM:SS`, with hours 00–23 and minutes/seconds 00–59. The portal adds seconds when the browser returns only hours and minutes.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

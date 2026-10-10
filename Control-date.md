# date control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal date control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-date.jpg)

**Minimal field JSON:**

```json
{
  "id": "date",
  "type": "date",
  "name": "Date"
}
```

**Full field JSON:**

```json
{
  "id": "date",
  "type": "date",
  "name": "Date",
  "default": "2000-01-01",
  "controls": [
    {
      "key": "",
      "type": "date",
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


**Default / example:** `"2000-01-01"`

Editable date input. State and MQTT payload use `YYYY-MM-DD`; calendar validity is checked, including leap years.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

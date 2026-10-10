# datetime control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal datetime control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-datetime.jpg)

**Minimal field JSON:**

```json
{
  "id": "datetime",
  "type": "datetime",
  "name": "Datetime"
}
```

**Full field JSON:**

```json
{
  "id": "datetime",
  "type": "datetime",
  "name": "Datetime",
  "default": "2000-01-01T00:00:00Z",
  "controls": [
    {
      "key": "",
      "type": "datetime",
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


**Default / example:** `"2000-01-01T00:00:00Z"`

Date/time input with an ISO-style string containing a timezone: for example `2026-10-02T12:30:00Z` or `2026-10-02T14:30:00+02:00`. Fractional seconds are accepted. The browser control sends a UTC `Z` value.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

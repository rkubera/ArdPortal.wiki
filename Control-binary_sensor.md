# binary_sensor control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal binary_sensor control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-binary_sensor.jpg)

**Minimal field JSON:**

```json
{
  "id": "binary_sensor",
  "type": "binary_sensor",
  "name": "Binary sensor"
}
```

**Full field JSON:**

```json
{
  "id": "binary_sensor",
  "type": "binary_sensor",
  "name": "Binary sensor",
  "default": false,
  "readonly": true,
  "controls": [],
  "ha": {
    "state_topic": "$state",
    "payload_on": "ON",
    "payload_off": "OFF"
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
| `readonly` | **Optional** | Omit to use the preset editability policy. |
| `controls` | **Optional** | Omit to use the preset controls; supplying an array replaces them. |
| `ha` | **Optional** | Omit to use automatic HA discovery; supplied properties override defaults. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Default / example:** `false`

Boolean measurement shown as a graphical status badge. Code must use a boolean, not the string `"ON"`. HA payloads are `ON`/`OFF`; its `device_class` can describe motion, a door or another binary condition.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

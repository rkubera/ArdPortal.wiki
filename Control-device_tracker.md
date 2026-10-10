# device_tracker control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal device_tracker control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-device_tracker.jpg)

**Minimal field JSON:**

```json
{
  "id": "device_tracker",
  "type": "device_tracker",
  "name": "Device tracker"
}
```

**Full field JSON:**

```json
{
  "id": "device_tracker",
  "type": "device_tracker",
  "name": "Device tracker",
  "default": "not_home",
  "readonly": true,
  "controls": [],
  "ha": {
    "state_topic": "$state",
    "payload_home": "home",
    "payload_not_home": "not_home"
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


**Default / example:** `"not_home"`

Read-only string state. The preset advertises `home` and `not_home` as the presence payloads. Report presence from code; the library does not locate a person or obtain GPS coordinates. Additional tracker discovery properties belong in `ha`.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

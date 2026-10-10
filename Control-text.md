# text control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal text control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-text.jpg)

**Minimal field JSON:**

```json
{
  "id": "room_temperature",
  "type": "text",
  "name": "Room temperature"
}
```

**Full field JSON:**

```json
{
  "id": "room_temperature",
  "type": "text",
  "name": "Room temperature",
  "default": 20.5,
  "unit_of_measurement": "°C",
  "device_class": "temperature",
  "state_class": "measurement"
}
```

**Properties in the full example:**

| Property | Required? | Meaning / default |
| --- | --- | --- |
| `id` | Required | Stable application key; unique across registered pages. |
| `type` | Required | Enabled field type. |
| `name` | Required title¹ | Display title; may be replaced by a nonempty `names` object. |
| `default` | **Optional** | Omit to use the built-in initial value. |
| `unit_of_measurement` | **Optional** | Optional unit for the measurement. |
| `device_class` | **Optional** | Optional HA measurement classification. |
| `state_class` | **Optional** | Optional HA statistical classification. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Appearance:** Read-only value

**Value:** Number or string (up to 512 bytes)

Update with a code setter; portal/MQTT commands cannot edit it. String values such as `"Ready"` use the same type.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

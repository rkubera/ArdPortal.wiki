# climate control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal climate control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-climate.jpg)

**Minimal field JSON:**

```json
{
  "id": "climate",
  "type": "climate",
  "name": "Climate",
  "min": 10,
  "max": 30
}
```

**Full field JSON:**

```json
{
  "id": "climate",
  "type": "climate",
  "name": "Climate",
  "min": 10,
  "max": 30,
  "step": 0.5,
  "modes": [
    "off",
    "heat",
    "cool",
    "auto"
  ],
  "fan_modes": [
    "auto",
    "low",
    "high"
  ],
  "default": {
    "temperature": 22,
    "current_temperature": 20.5,
    "mode": "heat",
    "fan_mode": "auto",
    "action": "heating"
  }
}
```

**Properties in the full example:**

| Property | Required? | Meaning / default |
| --- | --- | --- |
| `id` | Required | Stable application key; unique across registered pages. |
| `type` | Required | Enabled field type. |
| `name` | Required title¹ | Display title; may be replaced by a nonempty `names` object. |
| `min` | Required | Lower bound; required for this field type. |
| `max` | Required | Upper bound; must be greater than `min`. |
| `step` | **Optional** | Defaults to 1 for slider or 0.5 for climate. |
| `modes` | **Optional** | Omit to hide the climate mode selector. |
| `fan_modes` | **Optional** | Omit to hide the climate fan selector. |
| `default` | **Optional** | Omit to use the built-in initial value. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Appearance:** Circular temperature dial, plus/minus, optional mode buttons and fan selector

**Value:** Object with target/current temperature and optional mode/fan state

Requires `min`/`max`; `step` defaults to 0.5. `modes` and `fan_modes` are independently optional. See Climate state and commands below.


### Climate state and commands

Its range and
optional mode/fan lists are top-level definition properties. A typical value is
`{"temperature":21,"current_temperature":20,"mode":"heat","fan_mode":"auto"}`.
Omit `mode` or `fan_mode` if its corresponding list is absent. Temperature
commands use `_temperature`; mode uses `_mode`; fan mode uses `_fan`.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

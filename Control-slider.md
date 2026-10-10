# slider control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal slider control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-slider.jpg)

**Minimal field JSON:**

```json
{
  "id": "level",
  "type": "slider",
  "name": "Level",
  "min": 0,
  "max": 100
}
```

**Full field JSON:**

```json
{
  "id": "level",
  "type": "slider",
  "name": "Level",
  "min": 0,
  "max": 100,
  "step": 1,
  "default": 50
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
| `default` | **Optional** | Omit to use the built-in initial value. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Appearance:** Slider with a live numeric readout

**Value:** Number

Required `min`/`max`; `step` defaults to 1. The value must lie on the step grid starting at `min`.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

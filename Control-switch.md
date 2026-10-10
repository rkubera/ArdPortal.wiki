# switch control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal switch control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-switch.jpg)

**Minimal field JSON:**

```json
{
  "id": "enabled",
  "type": "switch",
  "name": "Enabled"
}
```

**Full field JSON:**

```json
{
  "id": "enabled",
  "type": "switch",
  "name": "Enabled",
  "default": false
}
```

**Properties in the full example:**

| Property | Required? | Meaning / default |
| --- | --- | --- |
| `id` | Required | Stable application key; unique across registered pages. |
| `type` | Required | Enabled field type. |
| `name` | Required title¹ | Display title; may be replaced by a nonempty `names` object. |
| `default` | **Optional** | Omit to use the built-in initial value. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Appearance:** Graphical on/off switch

**Value:** Boolean

Code uses `true`/`false`; MQTT commands use unquoted `ON`/`OFF`.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

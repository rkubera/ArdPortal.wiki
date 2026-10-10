# select control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal select control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-select.jpg)

**Minimal field JSON:**

```json
{
  "id": "profile",
  "type": "select",
  "name": "Profile",
  "options": [
    {
      "value": "eco",
      "name": "Economy"
    },
    {
      "value": "comfort",
      "name": "Comfort"
    }
  ]
}
```

**Full field JSON:**

```json
{
  "id": "profile",
  "type": "select",
  "name": "Profile",
  "options": [
    {
      "value": "eco",
      "name": "Economy"
    },
    {
      "value": "comfort",
      "name": "Comfort"
    }
  ],
  "default": "eco"
}
```

**Properties in the full example:**

| Property | Required? | Meaning / default |
| --- | --- | --- |
| `id` | Required | Stable application key; unique across registered pages. |
| `type` | Required | Enabled field type. |
| `name` | Required title¹ | Display title; may be replaced by a nonempty `names` object. |
| `options` | Required | 1–16 choices; each has `value` and `name` or `names`. |
| `default` | **Optional** | Omit to use the built-in initial value. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


**Appearance:** Rounded dropdown with translated option labels

**Value:** One option's string `value`

Each option accepts optional `names`. HA displays labels; discovery templates map those labels to/from stable MQTT values.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

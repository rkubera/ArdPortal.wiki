# infrared control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal infrared control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-infrared.jpg)

**Minimal field JSON:**

```json
{
  "id": "infrared",
  "type": "infrared",
  "name": "Infrared"
}
```

**Full field JSON:**

```json
{
  "id": "infrared",
  "type": "infrared",
  "name": "Infrared",
  "default": null,
  "controls": [
    {
      "key": "",
      "type": "action_json",
      "label": "ui_110",
      "command": ""
    }
  ],
  "ha": {
    "schema": "emitter",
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


**Appearance:** JSON input and Send button

**Value:** Valid JSON command; the application interprets and transmits it with its own IR hardware/driver. There is no built-in IR protocol implementation.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

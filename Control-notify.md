# notify control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal notify control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-notify.jpg)

**Minimal field JSON:**

```json
{
  "id": "notify",
  "type": "notify",
  "name": "Notify"
}
```

**Full field JSON:**

```json
{
  "id": "notify",
  "type": "notify",
  "name": "Notify",
  "default": null,
  "controls": [
    {
      "key": "",
      "type": "action_text",
      "label": "ui_109",
      "command": ""
    }
  ],
  "ha": {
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


**Appearance:** Text input and Send button

**Value:** String notification text, up to 512 bytes; the application delivers or processes it.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

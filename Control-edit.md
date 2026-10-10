# edit control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal edit control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-edit.jpg)

**Minimal field JSON:**

```json
{
  "id": "label",
  "type": "edit",
  "name": "Label"
}
```

**Full field JSON:**

```json
{
  "id": "label",
  "type": "edit",
  "name": "Label",
  "default": "Room"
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


**Appearance:** Rounded editable text input

**Value:** String, at most 128 bytes

Changes are sent automatically; MQTT accepts the text directly. Embedded NUL bytes are rejected.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

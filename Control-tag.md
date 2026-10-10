# tag control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal tag control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-tag.jpg)

**Minimal field JSON:**

```json
{
  "id": "tag",
  "type": "tag",
  "name": "Tag"
}
```

**Full field JSON:**

```json
{
  "id": "tag",
  "type": "tag",
  "name": "Tag",
  "default": "",
  "readonly": true,
  "controls": [],
  "ha": {
    "topic": "$state"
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


**Default / example:** `""`; example `"tag-123"`

Creates MQTT tag discovery. Publish the scanned identifier as a string with `portal.emitAppConfigEvent("reader", "tag-123")`; the library does not read a physical tag.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

# scene control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal scene control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-scene.jpg)

**Minimal field JSON:**

```json
{
  "id": "scene",
  "type": "scene",
  "name": "Scene"
}
```

**Full field JSON:**

```json
{
  "id": "scene",
  "type": "scene",
  "name": "Scene",
  "default": null,
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_108",
      "command": "",
      "payload": "ON"
    }
  ],
  "ha": {
    "command_topic": "$command",
    "payload_on": "ON"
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


**Appearance:** Gray rounded button with the scene name

**Value:** Literal string `ON`; activate a predefined application scene.

The main sketch groups two scene buttons in one Scenes field on the Actions
page: Morning (`demo_scene`)
and Evening (`demo_scene_evening`). Both receive `ON` with an empty command
suffix. Their callback reports the demo light as on, using bright white
(brightness 200) for Morning and dim warm orange (brightness 40) for Evening.
Replace that state simulation with nonblocking hardware control in your program.
Scene fields with the same optional `group.id` share one portal fieldset.
`group.name` and optional `group.names` label that group. Each scene keeps its own
field ID, MQTT topic and HA discovery entity.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

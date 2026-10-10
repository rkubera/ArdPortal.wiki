# update control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal update control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-update.jpg)

**Minimal field JSON:**

```json
{
  "id": "update",
  "type": "update",
  "name": "Update"
}
```

**Full field JSON:**

```json
{
  "id": "update",
  "type": "update",
  "name": "Update",
  "default": {
    "installed_version": "0.0.0",
    "latest_version": "0.0.0",
    "in_progress": false
  },
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_140",
      "command": "",
      "payload": "INSTALL"
    }
  ],
  "ha": {
    "state_topic": "$state",
    "command_topic": "$command",
    "payload_install": "INSTALL"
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


The control carries installed/latest firmware versions and an installation action. The portal preset displays the Install button; version metadata is used by the HA update entity.
Its default state is
`{"installed_version":"0.0.0","latest_version":"0.0.0","in_progress":false}`.
The Install button sends `INSTALL` on the base command topic and invokes
`onAppConfigCommand`. This entity does not automatically fetch firmware or invoke the
portal's OTA upload flow. Implement the update process and report version/progress
state from code. The separate built-in Update portal page handles uploaded images.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

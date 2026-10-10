# lawn_mower control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal lawn_mower control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-lawn_mower.jpg)

**Minimal field JSON:**

```json
{
  "id": "lawn_mower",
  "type": "lawn_mower",
  "name": "Lawn mower"
}
```

**Full field JSON:**

```json
{
  "id": "lawn_mower",
  "type": "lawn_mower",
  "name": "Lawn mower",
  "default": "docked",
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_139",
      "command": "start",
      "payload": "START"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_134",
      "command": "pause",
      "payload": "PAUSE"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_135",
      "command": "dock",
      "payload": "DOCK"
    }
  ],
  "ha": {
    "activity_state_topic": "$state",
    "start_mowing_command_topic": "$command:start",
    "pause_command_topic": "$command:pause",
    "dock_command_topic": "$command:dock"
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


The control provides Start mowing, Pause and Return to base buttons. Default
state is `"docked"`; command suffix/payload pairs are `_start`/`START`,
`_pause`/`PAUSE` and `_dock`/`DOCK`. Report `mowing`, `paused`, `returning` or
`docked` to update button selection. Raw state text is hidden. Scheduling,
navigation and safety interlocks belong to the application.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

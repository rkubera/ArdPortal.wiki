# alarm_control_panel control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal alarm_control_panel control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-alarm_control_panel.jpg)

**Minimal field JSON:**

```json
{
  "id": "alarm_control_panel",
  "type": "alarm_control_panel",
  "name": "Alarm control panel"
}
```

**Full field JSON:**

```json
{
  "id": "alarm_control_panel",
  "type": "alarm_control_panel",
  "name": "Alarm control panel",
  "default": "disarmed",
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_124",
      "command": "",
      "payload": "ARM_HOME"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_125",
      "command": "",
      "payload": "ARM_AWAY"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_126",
      "command": "",
      "payload": "ARM_NIGHT"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_127",
      "command": "",
      "payload": "DISARM"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_128",
      "command": "",
      "payload": "TRIGGER"
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "code_arm_required": false,
    "code_disarm_required": false,
    "code_trigger_required": false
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


The control provides Arm home, Arm away, Arm night, Disarm and Trigger
buttons. Its default state is `"disarmed"`; commands are `ARM_HOME`, `ARM_AWAY`,
`ARM_NIGHT`, `DISARM` and `TRIGGER` on the base topic. Matching reported states
are `armed_home`, `armed_away`, `armed_night`, `disarmed` and `triggered`.
The preset does not require a code and does not offer a PIN-entry field.
Changing HA code-related properties alone does not implement code handling in
the portal or firmware. The raw state string is hidden; selected buttons reflect
reported state.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

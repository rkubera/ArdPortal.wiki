# lock control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal lock control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-lock.jpg)

**Minimal field JSON:**

```json
{
  "id": "lock",
  "type": "lock",
  "name": "Lock"
}
```

**Full field JSON:**

```json
{
  "id": "lock",
  "type": "lock",
  "name": "Lock",
  "default": "LOCKED",
  "controls": [
    {
      "key": "",
      "type": "action",
      "label": "ui_122",
      "command": "",
      "payload": "LOCK"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_123",
      "command": "",
      "payload": "UNLOCK"
    },
    {
      "key": "",
      "type": "action",
      "label": "ui_117",
      "command": "",
      "payload": "OPEN"
    }
  ],
  "ha": {
    "command_topic": "$command",
    "state_topic": "$state",
    "payload_lock": "LOCK",
    "payload_unlock": "UNLOCK",
    "payload_open": "OPEN"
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


The control provides Lock, Unlock and Open buttons. Default reported state is
`"LOCKED"`; action payloads are `LOCK`, `UNLOCK` and `OPEN` on the base topic.
Report `LOCKED`, `LOCKING`, `UNLOCKED`, `UNLOCKING` or `OPEN` as appropriate.
Button matching ignores letter case. The raw state string is hidden in the portal;
button highlighting follows reported state, not merely the click.

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

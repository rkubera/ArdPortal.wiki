# device_trigger control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal device_trigger control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-device_trigger.jpg)

**Minimal field JSON:**

```json
{
  "id": "device_trigger",
  "type": "device_trigger",
  "name": "Device trigger"
}
```

**Full field JSON:**

```json
{
  "id": "device_trigger",
  "type": "device_trigger",
  "name": "Device trigger",
  "default": "PRESS",
  "readonly": true,
  "controls": [],
  "ha": {
    "automation_type": "trigger",
    "topic": "$state",
    "type": "button_short_press",
    "subtype": "button_1",
    "payload": "PRESS"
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


**Default / example:** `"PRESS"`

Creates HA MQTT `device_automation` discovery with `automation_type: "trigger"`, preset type `button_short_press`, subtype `button_1` and payload `PRESS`. Override these in `ha` to describe your trigger; emit the configured payload string.

## Read and update values from C++

These examples use the field ID from the JSON above and an existing `ArdPortal portal`. Run them after page registration has finished and `portal.portalAndAppConfigReady()` is true. Call `portal.loop()` frequently. Register callbacks once in `setup()`; do not repeat setters on every loop iteration.

This field represents a transient action/event, not a durable setting. Do not persist its command and automatically replay it after restart. The state setters are not a substitute for action execution or event publication.

### Publish an occurrence and read the current local value

```cpp
ArdJSON::JSONVar occurrence = "PRESS";
if (!occurrence.isValid() || !portal.emitAppConfigEvent("device_trigger", occurrence)) {
  Serial.println("Event rejected: MQTT disconnected, queue full or invalid value");
}
const ArdJSON::JSONVar current = portal.getAppConfigValue("device_trigger");
if (current.isValid()) Serial.println(ArdJSON::JSON.stringify(current));
```

An accepted event updates local RAM and, with MQTT enabled, queues a nonretained message. It does not write ArdFS. With MQTT enabled, a disconnected broker or full queue returns `false`; the occurrence is not stored for replay. Without MQTT, supported events update local RAM only.

### Save associated application data to ArdFS

Use a separate AppConfig key for metadata, such as the last processed action/event, not the transient field ID:

```cpp
// Persistent application metadata; this does not execute or emit the action.
if (!portal.setAppConfigValue("device_trigger_last_record", "processed")) {
  Serial.println("Metadata save rejected");
}
portal.flushPortalAndAppConfig(); // Optional; service completion through loop().
const ArdJSON::JSONVar saved = portal.getAppConfigValue("device_trigger_last_record");
if (saved.isValid()) Serial.println(ArdJSON::JSON.stringify(saved));
```

Register `onPortalAndAppConfigSaved()` once to observe the asynchronous ArdFS result. For RAM-only metadata, use an application variable instead of a storage setter:

```cpp
// Application-owned RAM; lost on restart and not published automatically.
static String lastRecord;
lastRecord = "processed";
Serial.println(lastRecord);
```

[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

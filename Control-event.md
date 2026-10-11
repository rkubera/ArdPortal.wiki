# event control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal event control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-event.jpg)

**Minimal field JSON:**

```json
{
  "id": "event",
  "type": "event",
  "name": "Event"
}
```

**Full field JSON:**

```json
{
  "id": "event",
  "type": "event",
  "name": "Event",
  "default": {
    "event_type": "press"
  },
  "readonly": true,
  "controls": [],
  "ha": {
    "state_topic": "$state",
    "event_types": [
      "press",
      "double_press",
      "long_press"
    ]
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


**Default / example:** `{"event_type":"press"}`; preset types `press`, `double_press`, `long_press`

Publish an object whose `event_type` belongs to `ha.event_types`. Additional event data may be included. See the C++ publication example below.

For `event`, a longer C++ example avoids confusing JSON quoting:

```cpp
ArdJSON::JSONVar event = ArdJSON::JSONVar::object();
event["event_type"] = "double_press";
event["button"] = 1;
portal.emitAppConfigEvent("wall_button", event);
```

## Read and update values from C++

These examples use the field ID from the JSON above and an existing `ArdPortal portal`. Run them after page registration has finished and `portal.portalAndAppConfigReady()` is true. Call `portal.loop()` frequently. Register callbacks once in `setup()`; do not repeat setters on every loop iteration.

This field represents a transient action/event, not a durable setting. Do not persist its command and automatically replay it after restart. The state setters are not a substitute for action execution or event publication.

### Publish an occurrence and read the current local value

```cpp
ArdJSON::JSONVar occurrence = ArdJSON::JSON.parse(R"JSON({"event_type":"double_press"})JSON");
if (!occurrence.isValid() || !portal.emitAppConfigEvent("event", occurrence)) {
  Serial.println("Event rejected: MQTT disconnected, queue full or invalid value");
}
const ArdJSON::JSONVar current = portal.getAppConfigValue("event");
if (current.isValid()) Serial.println(ArdJSON::JSON.stringify(current));
```

An accepted event updates local RAM and, with MQTT enabled, queues a nonretained message. It does not write ArdFS. With MQTT enabled, a disconnected broker or full queue returns `false`; the occurrence is not stored for replay. Without MQTT, supported events update local RAM only.

### Save associated application data to ArdFS

Use a separate AppConfig key for metadata, such as the last processed action/event, not the transient field ID:

```cpp
// Persistent application metadata; this does not execute or emit the action.
if (!portal.setAppConfigValue("event_last_record", "processed")) {
  Serial.println("Metadata save rejected");
}
portal.flushPortalAndAppConfig(); // Optional; service completion through loop().
const ArdJSON::JSONVar saved = portal.getAppConfigValue("event_last_record");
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

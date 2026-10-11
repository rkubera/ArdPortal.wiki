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

## Read and update values from C++

These examples use the field ID from the JSON above and an existing `ArdPortal portal`. Run them after page registration has finished and `portal.portalAndAppConfigReady()` is true. Call `portal.loop()` frequently. Register callbacks once in `setup()`; do not repeat setters on every loop iteration.

This field represents a transient action/event, not a durable setting. Do not persist its command and automatically replay it after restart. The state setters are not a substitute for action execution or event publication.

### Handle an action without saving it

```cpp
portal.onAppConfigCommand([](const String& field, const String& command,
                            const ArdJSON::JSONVar& value,
                            ArdPortal::ChangeSource source) {
  if (field != "notify") return false; // Add branches for other action IDs.
  Serial.println(ArdJSON::JSON.stringify(value));
  // Queue the hardware/application action here; keep this callback nonblocking.
  return true; // Acceptance, not confirmation of physical completion.
});
```

Portal and MQTT actions reach this callback. The action payload is available as `value`; `getAppConfigValue("notify")` returns the field's null state, not a command history. Keep a separate application variable if the last action needs to remain available in RAM.

### Save associated application data to ArdFS

Use a separate AppConfig key for metadata, such as the last processed action/event, not the transient field ID:

```cpp
// Persistent application metadata; this does not execute or emit the action.
if (!portal.setAppConfigValue("notify_last_record", "processed")) {
  Serial.println("Metadata save rejected");
}
portal.flushPortalAndAppConfig(); // Optional; service completion through loop().
const ArdJSON::JSONVar saved = portal.getAppConfigValue("notify_last_record");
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

# Dynamic subpages

[Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home) · [All topics](https://github.com/rkubera/ArdPortal/wiki/Home#start-here) · [Source](https://github.com/rkubera/ArdPortal)

## Dynamic portal pages and Home Assistant

Queue JSON definitions with `startAppConfigPageRegistration(definition)` before `begin()`, or
later from the Arduino task. Call `loop()` to complete registration and queue
subsequent pages from `onAppConfigPageRegistrationFinished()`. Register definitions on
every boot. The portal embeds only page menu metadata and fetches the active definition through `/api/pages?page=<id>`. Definition and selected-page state responses are generated cooperatively, one field per `loop()`, and transmitted in chunks of at most 256 bytes. They do not build a whole-page JSON tree or a whole response in RAM. Defaults and visibility use indexed field slices; memory is bounded by the page header and largest individual field/value, which must still fit in RAM. Selected-page state responses use HTTP connection-close framing because their length can change with current values. Static `PROGMEM`
definitions passed through `FPSTR()` remain in flash; only a compact index stays
in RAM. String definitions retain their JSON text in RAM. Individual fields are parsed on
demand and released after use. Pages larger than 32 KiB use the same
cooperative registration and HTTP streaming; 32-bit field offsets support sources
beyond 64 KiB. Use `PROGMEM` for large definitions to avoid retaining their source
text in RAM. The 4096-node page limit and individual-field JSON/memory limits remain. Application values use the existing journaled
configuration storage.
See the included dynamic-page examples for registration patterns.

The shared page/entity definition budget defaults to 256 KiB and can be overridden
in bytes before
including the library:

```cpp
#define ARDPORTAL_APP_CONFIG_MAX_DEFINITION_BYTES (128UL * 1024UL)
#include <ArdPortal.h>
```

This changes the definition budget, independently of persistent AppConfig storage.
It does not allocate a buffer of that size. Large definitions should use `PROGMEM`;
field counts, per-field JSON limits and available RAM still apply. Use the same
value in every translation unit that includes ArdPortal.

For a definition built dynamically, transfer its source buffer when it is no
longer needed by the application:

```cpp
String definition = buildPageDefinition();
if (!portal.startAppConfigPageRegistration(std::move(definition))) {
  // Rejection before acceptance leaves definition available for retry.
}
// After acceptance, definition has been moved; the portal retains its source.
```

This saves the additional source copy at registration; it still retains the text
in RAM. For fixed schemas, prefer the direct `FPSTR(PROGMEM_ARRAY)` overload.



### Dynamic JSON schema

| Page property | Required / default | Meaning |
| --- | --- | --- |
| `id` | Required | Unique page identifier; used in `/p/<id>` and form requests. |
| `name` | Recommended default title | Required unless a nonempty `names` object supplies titles. `Home`/`home` places the form on Start. |
| `names` | Optional | Language-code-to-title object, e.g. `{"en":"Settings","de":"Einstellungen"}`. No separate `default` language key is needed; use `name`. |
| `order` | Required integer | Position among dynamic links; does not reorder built-in pages. |
| `fields` | Required nonempty array | Field definitions; field IDs are globally unique, not page-local. |
| `visibleWhen` | Optional | A dependency rule applying to the menu link, content, all fields and HA entities. See the cascade example below. |

| Field property | Applies to | Meaning |
| --- | --- | --- |
| `id`, `type`, `name`, `names` | All fields | Identifier, enabled control type, default/localized title. Titles follow the page rules. |
| `default` | All fields | Initial JSON value; must satisfy type/range/schema rules. Missing values use the control's default, not automatically an empty string for every type. |
| `persist` | Basic and descriptor-based fields | `false` keeps Portal/MQTT/API setting changes in RAM; state setters are always RAM-only. Omission uses the field preset/default policy. |
| `visibleWhen` | All fields | A field's own condition, combined with its page condition and upstream visibility. |
| `icon` | HA entities | Optional `mdi:...` override (5–80 bytes); omitted uses the switch preset icon or HA defaults for other types. |
| `ha` | HA entities | Discovery overrides; identity/name/device/availability remain managed by the library. Ignored by HA when HA is disabled. |
| `unit_of_measurement`, `device_class`, `state_class`, `entity_category` | Compatible HA entities | Measurement/classification metadata copied into discovery; choose values supported by the target HA component. |
| `min`, `max`, `step` | Basic slider/climate | Numeric bounds with `min < max`; positive step; values must match the step grid. |
| `options` | Basic select | Nonempty array of unique string `value` plus `name` and optional `names`; up to 16 choices. |
| `modes`, `fan_modes` | Basic climate | Independently optional nonempty lists; omitted controls are absent rather than implicitly enabled. |
| `controls` | Descriptor-based fields | Replace the preset's control array; see the descriptor property/type table below. |
| `group` | Scene | Shared `id`, `name`, optional `names` group several scene buttons in one fieldset. Each scene retains its own globally unique field ID. |

`extended`, `_pageVisibleWhen` and preset flags such as `action_only` are internal
normalization metadata, not application configuration keys or feature switches.
A field ID does not create a C++ variable: access its value through
`getAppConfigValue(id)`. Definitions are immutable after registration; the public
API does not remove/replace a page or edit a registered schema. Runtime additions
appear automatically during the portal status refresh (normally every 1 second),
without resetting existing controls or unsaved edits.

### Home controls on Start

A page with `name: "Home"` or `name: "home"` displays on Start in its own rounded
card, above the separate Info card, with the current device name as its heading. Info always includes the Device name row, including when Home is present.
It adds no extra navigation link. Recognition
uses the default `name` (case-insensitive), so changing the portal language does
not move the page. Its `id` remains the page ID for config updates; fields keep
normal persistence, live WebSocket updates, MQTT and HA discovery. This requires
`ARDPORTAL_ENABLE_DYNAMIC_PAGES`.

```cpp
static const char HOME_PAGE[] PROGMEM = R"JSON({
  "id":"home", "name":"Home", "order":0,
  "fields":[
    {"id":"reading", "type":"text", "name":"Reading",
     "default":"Unavailable", "persist":false}
  ]
})JSON";
// Queue before portal.begin(); completion is reported from loop().
portal.startAppConfigPageRegistration(FPSTR(HOME_PAGE));
```

The DHT example registers Home for its two measurements and a separate Settings page
for units, calibration and MQTT update rate. Field IDs are unique across pages;
move a field into Home rather than registering the same field twice.


```cpp
static const char LIGHTING_PAGE[] PROGMEM = R"JSON({
  "id":"lighting", "name":"Lighting", "order":10,
  "fields":[
    {"id":"brightness","type":"slider","name":"Brightness",
     "min":0,"max":100,"step":1,"default":50},
    {"id":"enabled","type":"switch","name":"Enabled","default":false}
  ]
})JSON";
// Queue this page only once the preceding registration has completed.
portal.startAppConfigPageRegistration(FPSTR(LIGHTING_PAGE));
portal.onAppConfigValueChanged([](const String& key, const ArdJSON::JSONVar& value,
                                 ArdPortal::ChangeSource source) {
  // Apply the current value to your hardware here; keep the callback short.
  // Sources: Application, Portal, Mqtt, FactoryReset.
});
```

Dynamic pages appear in a separate second navigation row with a slightly different
button colour. `order` sorts that row; built-in pages keep their existing order.
Pages have URLs `/p/<id>`. `name` is the default label. Optional `names` translations
use the selected language (or its base code), then fall back to `name`. Without `name`, it tries English then the first
available translation. Changing language preserves unsaved edits.
Add labels under additional language codes to support your own portal languages.
A page added at runtime appears after refreshing the browser.

Every page requires `id`, integer `order`, a nonempty `fields` array, and a title.
Every field requires `id`, `type` and a title. Prefer `name` as the default title
and add optional `names` translations; a nonempty `names` object alone is also
accepted. `default` is optional.
Select options use `value`, `name` and optional `names` in the same way.
IDs contain 1–48 ASCII letters, digits, underscores or hyphens. Field IDs must be
unique across all pages; they are application keys and MQTT command names.
`availability` and `status` are reserved; climate command suffixes must not collide
with other field IDs. The completion callback reports `false` for invalid definitions, duplicate IDs,
unsupported controls or resource limits. Only immediate rejection returns `false` from `startAppConfigPageRegistration()`. Limits: 16 pages, 1024 fields in total across all pages,
256 KiB of total definitions by default (configurable; no separate 32 KiB page limit), 80-byte labels, 16 select options, 128-byte editable
text values (512 bytes for read-only text),
and the 8 KiB application configuration payload. The 1024-field limit
does not guarantee that all values fit in persistent AppConfig or available heap.
The storage budget is designed for a 128 KiB region: serialized PortalConfig is
limited to 5 KiB (`MaxPortalConfigBytes`), including a CA certificate of up to
4096 bytes, and serialized AppConfig to 8192 bytes (`MaxAppConfigBytes`). These
budgets count JSON keys, quotes and escaping. Certificate and remaining network/
device settings must fit together within the PortalConfig budget. Both parts,
including the outer JSON object, fit within `MaxConfigDocumentBytes` (13376 bytes).
Even worst-case journal escaping fits each record in seven 4 KiB sectors; two
journal slots fit within one 64 KiB bank after its 4 KiB header. Additional ArdFS
files consume the remaining space and can still cause capacity errors. This is a
flash-size guarantee for the portal document, not a guarantee of available heap.
Configure at least 128 KiB of filesystem/storage space in the board flash layout
(or ESP32 partition table) to use the full budgets. ArdPortal does not resize it.
Field tracking uses fixed masks covering all 1024 fields, including MQTT and HA
dependencies. Each discovery message
must fit the bounded MQTT buffer, including space for a future device name.

| `type` | Value and definition | HA entity |
| --- | --- | --- |
| `slider` | Number; required `min`/`max`, optional positive `step` (default 1) | MQTT number, slider mode |
| `text` | Number or string; read-only in portal and MQTT, writable from code | MQTT sensor |
| `select` | String; required `options: [{"value":"eco","names":{"en":"Eco"}}]` | MQTT select |
| `switch` | Boolean | MQTT switch, `ON`/`OFF` payloads |
| `edit` | Editable string | MQTT text |
| `climate` | Object described below | MQTT climate |

An undefined key uses its declared default. Without `default`, sliders start at
`min`, switches at false, selects at their first option, and text controls empty.
Defaults do not trigger flash writes. Saved values that no longer match a field
schema use its default when read/rendered. Setters validate registered fields;
unregistered application keys remain general JSON values. Portal form saves are
atomic and reject writes to read-only fields. Dynamic controls apply changes automatically, without Save or Cancel buttons.
Typing and slider input are coalesced for 200 ms. WebSocket change notifications through `/api/events`
refresh displayed values after changes from code, MQTT or HA; a three-second poll
also recovers missed notifications. Active edits are preserved until submitted.

Climate example:

```json
{
  "id":"thermostat", "type":"climate", "name":"Thermostat", "names":{"en":"Thermostat"},
  "min":10, "max":30, "step":0.5,
  "modes":["off","heat","cool","auto"],
  "fan_modes":["auto","low","medium","high"],
  "icon":"mdi:thermostat",
  "default":{"temperature":21,"current_temperature":20,"mode":"off","fan_mode":"auto"}
}
```

`modes` and `fan_modes` are independently optional: omit either to omit its portal
control and HA command/state topics. Supported climate modes are `off`, `heat`,
`cool`, `auto`, `dry`, `fan_only`; fan modes are application-defined IDs.
Both lists must be nonempty when supplied. Climate values require `temperature`;
`current_temperature` may be a number, null or omitted. Include `mode`/`fan_mode`
only when their corresponding lists exist. Without an explicit default, the target
starts at `min`, current temperature is null, and optional controls use their
first listed values. The default temperature step is 0.5 °C. Portal and MQTT
commands preserve the measured temperature and optional `action` (a string up
to 32 bytes); update these reported values from code.
The library exposes controls and values; the application operates the actual
heater, cooler and fan.

### Cooperative registration of large pages

`startAppConfigPageRegistration()` uses the same public lifecycle for all page sizes.
`true` means the job was accepted; state is `Pending`, and the page is not yet
registered. Validation success/failure is always delivered exactly once through
`onAppConfigPageRegistrationFinished(bool)` from `portal.loop()`, after the start
method returns. `false` means immediate rejection (input/busy/features/resources);
no completion callback is issued for a job that was not accepted.

Definitions up to 2048 bytes with at most 8 fields are completely validated and
registered in one loop pass. Larger definitions/field counts use the cooperative
work budget across passes. Both modes use the same schema, limits, diagnostics,
atomic commit and callback contract. Install the callback before registering,
call `portal.begin()` and keep calling `portal.loop()` to advance pending jobs.

```cpp
portal.onAppConfigPageRegistrationFinished([](bool success) {
  if (success) {
    // The page and its fields are now registered. Restore application hardware
    // only once portalAndAppConfigReady() is also true.
    Serial.println("Page registered");
  } else {
    const auto& error = portal.appConfigRegistrationError();
    Serial.printf("%s: %s: %s\n", error.stage, error.fieldId.c_str(),
                  error.reason.c_str());
  }
  // This callback may queue the next page with startAppConfigPageRegistration().
});
if (!portal.startAppConfigPageRegistration(FPSTR(PAGE_DEFINITION))) {
  Serial.println(portal.appConfigRegistrationError().reason);
}
portal.begin();
```

`appConfigPageRegistrationState()` returns `Idle`, `Pending`, `Succeeded` or
`Failed` from `ArdPortal::AppConfigPageRegistrationState`.
`appConfigPageRegistrationBusy()` reports a pending job.
`appConfigPageRegistrationProcessedFields()` and
`appConfigPageRegistrationTotalFields()` report index-building progress; the total
becomes available after the initial scan. Discovery is checked while building
the index; dependency and command-collision checks can remain after the field
count reaches its total.

For larger pages, each loop runs up to 16 registration units within a cooperative
2 ms budget, after servicing HTTP, MQTT and HA. Tune
`Options::appConfigRegistrationMaxOperationsPerLoop` and
`Options::appConfigRegistrationWorkBudgetMs` (both nonzero) when necessary.
Scanning consumes at most 1024 source bytes per unit. The first pass scans the
structure, counts fields and parses the header; the index pass parses/validates
each field once and checks its Discovery payload. Only fields with dependencies
or generated command names need an additional read. Existing command owners are
read only when a new ID could collide with their generated topic suffixes; other
registered definitions are not reparsed. No whole-page DOM or whole PROGMEM
source copy is created.

The time budget is checked between units; parsing/normalizing one unusually large
field/header value cannot be interrupted. Small pages finish in one loop pass
and are not constrained by the cooperative time budget.

Only one job can be pending. Other page/entity registrations are rejected with a
`busy` error until it finishes. Queue successive pages from the completion
callback; it runs after staging allocations are released. Callbacks run once for
accepted jobs, including validation failures, not for immediate input/busy/feature rejection.
Any page queued from inside a completion callback starts work in a later loop pass,
avoiding recursive callbacks and processing another job in the same batch. Page
registration requires dynamic AppConfig support and does not advance during OTA
or a pending restart. The `const String&` overload owns a copy of the input. The `String&&` overload
takes ownership on acceptance without copying the source buffer; PROGMEM sources
must remain immutable and alive for the portal lifetime.

A staged page is invisible to HTTP, MQTT and HA until final commit. Failure frees
it without changing registered pages, field indices or Discovery. Field references
may point forward within the same page or to already registered fields, not to
pages still waiting to be queued. Startup configuration loading and page
registration complete independently: check both before reading/applying newly
registered field defaults. An open portal detects new pages through its regular status refresh and fetches
only the lightweight menu catalog (`/api/page-catalog`). New menu entries appear
without reloading or rebuilding existing controls; only a newly active page
definition is fetched. All page sizes finish through `loop()`. Sketches should use
the completion callback to queue each next page, or wait until the pending job
finishes before submitting another. See `examples/DynamicPages/DynamicPages.ino`
for a pattern that supports both modes.

### Page registration diagnostics

`startAppConfigPageRegistration()` returns `false` only when the job cannot be accepted. Inspect the
error after a rejected call and inside `onAppConfigPageRegistrationFinished(false)` for later
validation, memory or Discovery failures:

```cpp
auto reportError = []() {
  const auto& error = portal.appConfigRegistrationError();
  Serial.printf("Registration: stage=%s field=%s reason=%s\n",
                error.stage, error.fieldId.c_str(), error.reason.c_str());
};
portal.onAppConfigPageRegistrationFinished([reportError](bool success) {
  if (!success) reportError();
});
if (!portal.startAppConfigPageRegistration(FPSTR(PAGE_DEFINITION))) reportError();
```

The result contains `stage`, `fieldId` and `reason`. Stages distinguish input,
JSON parsing, page/field validation, descriptor normalization, limits, registry
allocation, serialization, field indexing, command collisions and HA Discovery.
Parser errors include the byte offset and distinguish memory exhaustion from
input/node/depth/string/container limits. Discovery overflow reports payload
size and MQTT capacity. `fieldId` is empty when no field can be identified, for
example a JSON parse error or page allocation failure. A successful page
registration clears the previous error; copy the result if retaining it across
another registration. The getter works even with Console diagnostics disabled.
Failures are also sent to Console > Messages when
`ARDPORTAL_ENABLE_CONSOLE_MESSAGES` is enabled. Rejected pages are rolled back and do not
restart Discovery.

### Flash page definitions and MQTT identity

The existing `startAppConfigPageRegistration(const __FlashStringHelper*)` overload keeps the page source in flash for the portal lifetime. HA topic overrides may contain `$device`, for example `"state_topic":"stat/$device/temperature"`. Only `ha.topic` and HA properties ending in `_topic` expand this token, using the current normalized MQTT device name. Names, payloads and Jinja templates are unchanged. Identity changes are resolved when a field is read; field IDs and HA unique IDs are unchanged.

Dynamic page definition responses are framed by connection close, without Content-Length. Clients must consume the body until EOF. Memory admission checks the largest field working set before committing HTTP success, and temporary fragment failures preserve cursors for cooperative retry. The existing inactivity deadline still bounds stalled responses.

For conditional pages and fields, see [Dependent fields](https://github.com/rkubera/ArdPortal/wiki/Dependent-Fields).
For field values and composite schemas, see [Controls](https://github.com/rkubera/ArdPortal/wiki/Controls).

![Dynamic DHT settings page](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/Demo8.png)

---

[Back to documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

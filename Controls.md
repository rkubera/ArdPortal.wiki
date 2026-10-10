# All controls

[Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home) · [All topics](https://github.com/rkubera/ArdPortal/wiki/Home#start-here) · [Source](https://github.com/rkubera/ArdPortal)

### Complete control reference

There are **30 field types**: six basic controls and 24 descriptor-based types.
The examples below describe the built-in presets shipped with this library,
not every capability that Home Assistant may support. Register a field with its
`id`, `type` and `name`; add only the options you need. Field IDs are stable
application keys, not C++ variable declarations.

#### Basic controls

| Type | Portal representation | Value | Definition options and example |
| --- | --- | --- | --- |
| `slider` | Slider with a live numeric readout | Number | Required `min`/`max`; `step` defaults to 1. Example: `{"id":"level","type":"slider","name":"Level","min":0,"max":100,"step":5,"default":50}`. The value must lie on the step grid starting at `min`. |
| `text` | Read-only value | Number or string (up to 512 bytes) | Example: `{"id":"room_temperature","type":"text","name":"Room temperature","default":20.5,"unit_of_measurement":"°C","device_class":"temperature","state_class":"measurement"}`. Update with a code setter; portal/MQTT commands cannot edit it. String values such as `"Ready"` use the same type. |
| `select` | Rounded dropdown with translated option labels | One option's string `value` | Example: `{"id":"profile","type":"select","name":"Profile","options":[{"value":"eco","name":"Eco"},{"value":"normal","name":"Normal"}]}`. Each option accepts optional `names`. HA displays labels; discovery templates map those labels to/from stable MQTT values. |
| `switch` | Graphical on/off switch | Boolean | Example: `{"id":"enabled","type":"switch","name":"Enabled","default":false}`. Code uses `true`/`false`; MQTT commands use unquoted `ON`/`OFF`. |
| `edit` | Rounded editable text input | String, at most 128 bytes | Example: `{"id":"label","type":"edit","name":"Label","default":"Room"}`. Changes are sent automatically; MQTT accepts the text directly. Embedded NUL bytes are rejected. |
| `climate` | Circular temperature dial, plus/minus, optional mode buttons and fan selector | Object with target/current temperature and optional mode/fan state | Requires `min`/`max`; `step` defaults to 0.5. `modes` and `fan_modes` are independently optional. See the climate definition and value rules above. |

#### Measurements and scalar settings

These types use built-in descriptors. Unlike a basic `select`, descriptor-based
select controls store their allowed values as an array of strings in `controls`.

| Type | Default value | Behavior and supported preset options |
| --- | --- | --- |
| `binary_sensor` | `false` | Boolean measurement shown as a graphical status badge. Code must use a boolean, not the string `"ON"`. HA payloads are `ON`/`OFF`; its `device_class` can describe motion, a door or another binary condition. |
| `date` | `"2000-01-01"` | Editable date input. State and MQTT payload use `YYYY-MM-DD`; calendar validity is checked, including leap years. |
| `time` | `"00:00:00"` | Editable time input. Stored state and MQTT payload use `HH:MM:SS`, with hours 00–23 and minutes/seconds 00–59. The portal adds seconds when the browser returns only hours and minutes. |
| `datetime` | `"2000-01-01T00:00:00Z"` | Date/time input with an ISO-style string containing a timezone: for example `2026-10-02T12:30:00Z` or `2026-10-02T14:30:00+02:00`. Fractional seconds are accepted. The browser control sends a UTC `Z` value. |
| `device_tracker` | `"not_home"` | Read-only string state. The preset advertises `home` and `not_home` as the presence payloads. Report presence from code; the library does not locate a person or obtain GPS coordinates. Additional tracker discovery properties belong in `ha`. |

#### Lights, fans and opening controls

Composite values must include all properties present in their declared `default`.
Changing one property through the portal preserves the remaining properties.
Additional telemetry properties are allowed, within the 1024-byte extended
composite-state limit. The application is responsible for operating hardware.

**`light`** displays a power toggle, brightness slider (0–255, step 1) and a rounded
color swatch opening the browser color picker. Its preset uses RGB and JSON MQTT
commands. The default is:

```json
{"state":"OFF","brightness":128,"color":{"r":255,"g":255,"b":255},"color_mode":"rgb"}
```

The color swatch has no visible label by default. Set optional `colorLabel` on
the light field to display a dedicated label above it. Optional `colorLabels`
provides translations using the same language keys as `names`. These properties
affect the portal only; they do not rename the HA entity.

```json
{"id":"backlight","type":"light","name":"Backlight","colorLabel":"Color","colorLabels":{"en":"Color","pl":"Kolor"}}
```

`state` is `ON` or `OFF`; each RGB channel is an integer from 0 to 255. HA commands
can contain only changed properties, for example `{"state":"ON","brightness":200}`
or `{"color":{"r":255,"g":80,"b":0}}`, on the base command topic. The library
merges supported properties into the existing state. The preset does not provide
color-temperature or effect controls; these require matching custom discovery,
controls and application behavior.

**`fan`** displays power, speed (0–100%), oscillation and direction. Its default is:

```json
{"state":"OFF","percentage":0,"oscillation":"oscillate_off","direction":"forward"}
```

Oscillation accepts `oscillate_on`/`oscillate_off`; direction accepts
`forward`/`reverse`. Power uses the base command topic with `ON`/`OFF`; numeric
speed uses `_percentage`, oscillation `_oscillation`, and direction `_direction`.
Changing speed does not automatically turn on the fan.

**`cover`** provides Open, Close and Stop buttons plus position and tilt sliders,
both 0–100 in steps of 1. Its default is
`{"state":"closed","position":0,"tilt":0}`. Action payloads are `OPEN`, `CLOSE`
and `STOP` on the base command topic; numeric position and tilt use `_position`
and `_tilt`. Report `open`, `opening`, `closed`, `closing` or `stopped` to highlight
the matching button. Action acceptance alone does not change reported position.

**`valve`** provides Open/Close buttons and a position slider (0–100, step 1).
Its default is `{"state":"closed","position":0}`. The built-in Open and Close
buttons send action payloads `100` and `0`; intermediate numeric positions use
the same base command topic. Endpoint action payloads invoke `onAppConfigCommand`.
Report the resulting state/position separately, for example
`{"state":"open","position":100}`.

#### Climate-style widgets

**`climate`** is the basic thermostat control described above. Its range and
optional mode/fan lists are top-level definition properties. A typical value is
`{"temperature":21,"current_temperature":20,"mode":"heat","fan_mode":"auto"}`.
Omit `mode` or `fan_mode` if its corresponding list is absent. Temperature
commands use `_temperature`; mode uses `_mode`; fan mode uses `_fan`.

**`humidifier`** uses a circular humidity dial (0–100%, step 1), power toggle and
mode selector. The built-in default is:
Its modes use rounded buttons like Climate, with the current mode also shown
inside the dial. Its active arc uses solid dark blue while on and gray while off.

```json
{"state":"OFF","humidity":50,"current_humidity":null,"mode":"normal"}
```

The preset modes are `normal` and `eco`. Power uses base-topic `ON`/`OFF`, target
humidity uses `_humidity`, and mode uses `_mode`. Publish a complete value from
code when reporting measured humidity. To change the humidity range or mode
list, replace the appropriate `controls` entries and matching `ha` properties;
top-level climate `modes`/`fan_modes` do not configure this descriptor.

**`water_heater`** uses a temperature dial (30–80 °C, step 1) and mode selector.
Its mode selector uses rounded buttons like Climate, and the current mode appears
inside the dial. Its dial uses solid dark orange in active modes and gray in `off` mode.

Its default is `{"temperature":50,"current_temperature":null,"mode":"off"}`.
Preset modes are `off`, `eco`, `electric`, `performance`, `heat_pump` and
`high_demand`. Commands use `_temperature` and `_mode`. The preset has no fan
control. Custom ranges require matching slider `controls` and HA
`min_temp`/`max_temp`; changing a top-level `min` alone is insufficient.

Climate displays the optional reported `action` inside the dial, for example
`heating`, `cooling`, `idle`, or `off`. Set it with `setAppConfigStateValue` as part of
the climate value; portal edits preserve it. Without an action, the portal shows
Off for off mode and Idle otherwise. Humidifier displays its current mode in the
same position. Standard action and mode names use the installed language catalog.

Dials can be dragged or operated with plus/minus and keyboard input. Current
measurements are shown as gray dots; missing measurements hide the dot. These
widgets display reported values and settings, not a thermostat algorithm.

#### Sirens and security

**`siren`** provides power, tone, duration and volume controls. Its default is:

```json
{"state":"OFF","tone":"alarm","duration":10,"volume_level":0.5}
```

Tones are `alarm`/`bell`; duration is 1–300 seconds in steps of 1; volume is 0–1
in steps of 0.1. Commands use JSON on the base topic, for example
`{"state":"ON","tone":"bell","duration":30,"volume_level":0.4}`. Partial JSON
commands preserve omitted properties. The library does not start a timer or
stop a physical siren after `duration`; implement that behavior in the application.

**`lock`** provides Lock, Unlock and Open buttons. Default reported state is
`"LOCKED"`; action payloads are `LOCK`, `UNLOCK` and `OPEN` on the base topic.
Report `LOCKED`, `LOCKING`, `UNLOCKED`, `UNLOCKING` or `OPEN` as appropriate.
Button matching ignores letter case. The raw state string is hidden in the portal;
button highlighting follows reported state, not merely the click.

**`alarm_control_panel`** provides Arm home, Arm away, Arm night, Disarm and Trigger
buttons. Its default state is `"disarmed"`; commands are `ARM_HOME`, `ARM_AWAY`,
`ARM_NIGHT`, `DISARM` and `TRIGGER` on the base topic. Matching reported states
are `armed_home`, `armed_away`, `armed_night`, `disarmed` and `triggered`.
The preset does not require a code and does not offer a PIN-entry field.
Changing HA code-related properties alone does not implement code handling in
the portal or firmware. The raw state string is hidden; selected buttons reflect
reported state.

#### Robots and firmware actions

**`vacuum`** provides Clean, Stop, Pause, Return to base, Locate and Clean spot
buttons, a fan-speed selector, and a JSON custom-command input. Its default is
`{"state":"docked","fan_speed":"normal"}`. Base-topic action payloads are
`start`, `stop`, `pause`, `return_to_base`, `locate` and `clean_spot`.
Fan speed accepts `quiet`, `normal` or `turbo` on `_fan`; custom JSON uses `_custom`.
States such as `cleaning`, `idle`, `paused`, `returning` and `docked` highlight
matching operating buttons. The program can additionally report an optional
`action` property (`start`, `stop`, `pause`, `return_to_base`, `locate`, or
`clean_spot`) using `setAppConfigStateValue`. When present, this property selects the
active button, including Locate and Clean spot, until the program updates it.
There is no automatic timeout or local selection based on a click. The demo
callback reports both operating state and the selected action. Raw state text is hidden.

**`lawn_mower`** provides Start mowing, Pause and Return to base buttons. Default
state is `"docked"`; command suffix/payload pairs are `_start`/`START`,
`_pause`/`PAUSE` and `_dock`/`DOCK`. Report `mowing`, `paused`, `returning` or
`docked` to update button selection. Raw state text is hidden. Scheduling,
navigation and safety interlocks belong to the application.

**`update`** reports installed/latest firmware versions and an installation action.
Its default is
`{"installed_version":"0.0.0","latest_version":"0.0.0","in_progress":false}`.
The Install button sends `INSTALL` on the base command topic and invokes
`onAppConfigCommand`. This entity does not automatically fetch firmware or invoke the
portal's OTA upload flow. Implement the update process and report version/progress
state from code. The separate built-in Update portal page handles uploaded images.

#### Explicit actions

These four field types keep `null` as their state/default. They invoke
`onAppConfigCommand`; they are not persistent switches and are not periodically replayed.
Action submission requires an installed `onAppConfigCommand` callback. Commands submitted
from the portal execute locally even when MQTT is disconnected. A callback returning
`false` rejects the command; returning `true` acknowledges acceptance, not physical
completion. This behavior also applies to action buttons in composite devices.
All use the base command topic.

| Type | Portal control | Command value and intended application behavior |
| --- | --- | --- |
| `button` | Action button | Literal string `PRESS`; perform a short operation, such as queuing a calibration. |
| `scene` | Gray rounded button with the scene name | Literal string `ON`; activate a predefined application scene. |
| `notify` | Text input and Send button | String notification text, up to 512 bytes; the application delivers or processes it. |
| `infrared` | JSON input and Send button | Valid JSON command; the application interprets and transmits it with its own IR hardware/driver. There is no built-in IR protocol implementation. |

The main sketch groups two scene buttons in one Scenes field on the Actions
page: Morning (`demo_scene`)
and Evening (`demo_scene_evening`). Both receive `ON` with an empty command
suffix. Their callback reports the demo light as on, using bright white
(brightness 200) for Morning and dim warm orange (brightness 40) for Evening.
Replace that state simulation with nonblocking hardware control in your program.
Scene fields with the same optional `group.id` share one portal fieldset.
`group.name` and optional `group.names` label that group. Each scene keeps its own
field ID, MQTT topic and HA discovery entity.

Action-text and JSON inputs require an explicit Send. This avoids transmitting
an action on every keystroke. Action JSON is bounded to 1500 serialized bytes
with at most 512 nodes; full MQTT packet limits still apply.

#### Events and automation triggers

These fields are read-only in the portal. Use `emitAppConfigEvent` for an occurrence,
not a persistent setter: events are nonretained, queued only while MQTT is
connected, and are not replayed on reconnect or during periodic refresh.

| Type | Default/example | Publication behavior |
| --- | --- | --- |
| `event` | Default `{"event_type":"press"}`; preset types `press`, `double_press`, `long_press` | Publish an object whose `event_type` belongs to `ha.event_types`. Additional event data may be included. See the C++ publication example below. |
| `device_trigger` | Default `"PRESS"` | Creates HA MQTT `device_automation` discovery with `automation_type: "trigger"`, preset type `button_short_press`, subtype `button_1` and payload `PRESS`. Override these in `ha` to describe your trigger; emit the configured payload string. |
| `tag` | Default `""`; example `"tag-123"` | Creates MQTT tag discovery. Publish the scanned identifier as a string with `portal.emitAppConfigEvent("reader", "tag-123")`; the library does not read a physical tag. |

For `event`, a longer C++ example avoids confusing JSON quoting:

```cpp
ArdJSON::JSONVar event = ArdJSON::JSONVar::object();
event["event_type"] = "double_press";
event["button"] = 1;
portal.emitAppConfigEvent("wall_button", event);
```

#### Customizing descriptor-based fields

`ha` overrides discovery properties; `controls` replaces the entire built-in
control array rather than merging entries by key. `default` describes the complete
initial state. Keep all three consistent. The basic `slider` declares its range directly; composite ranges and mode lists
need explicit control overrides.
Reserved discovery identity/name/device/availability properties are managed by
the library. `$state`, `$command` and `$command:<suffix>` are expanded in direct
string-valued `ha` properties, not recursively inside arbitrary nested JSON.

A control's `key` selects a property in a composite state; empty `key` selects the
whole scalar value. `command` is a suffix, without the leading underscore; empty
`command` uses the base field topic. `name` and optional `names` customize portal
labels; `label` can reference a catalog UI key. The available control descriptors
are:

| Control `type` | Additional properties | Behavior |
| --- | --- | --- |
| `slider` | `min`, `max`, positive `step` | Numeric range with live readout; values must match the range and step. |
| `switch` | Optional string `on`/`off` | Boolean by default, or the configured string values; rendered as a graphical switch. |
| `select` | `options: ["eco","normal"]` | String dropdown; this descriptor syntax differs from a basic field's translated option objects. |
| `color` | None | RGB object with integer `r`, `g`, `b` channels, each 0–255. |
| `edit` | None | Editable string. |
| `date`, `time`, `datetime` | None | Strings following the formats listed above. |
| `action` | `payload` | Button invoking `onAppConfigCommand` with the declared payload. |
| `action_text` | None | Text input and explicit Send; invokes `onAppConfigCommand`. |
| `action_json` | None | JSON input and explicit Send; invokes `onAppConfigCommand`. |

For example, a humidifier with a narrower target range and a custom mode:

```json
{
  "id":"room_humidifier","type":"humidifier","name":"Room humidifier",
  "default":{"state":"OFF","humidity":45,"current_humidity":null,"mode":"quiet"},
  "ha":{"min_humidity":30,"max_humidity":70,"modes":["quiet","normal"]},
  "controls":[
    {"key":"state","type":"switch","name":"Power","command":"","on":"ON","off":"OFF"},
    {"key":"humidity","type":"slider","name":"Humidity","command":"humidity","min":30,"max":70,"step":1},
    {"key":"mode","type":"select","name":"Mode","command":"mode","options":["quiet","normal"]}
  ]
}
```

Changing a preset without matching its HA topics/templates can produce a portal
that works locally but does not communicate correctly with HA. The full demo in
the external `ArdUI.ino` demo and `examples/DynamicPages` are starting points; use actual hardware
feedback in production. The library does not enforce a whitelist of physical
operating states for action-only devices; the state examples above identify the
values recognized by the shipped portal button highlighting.

### Widget appearance and state feedback

The portal renders `humidifier` with the same circular dial as `climate`, using
percent humidity instead of temperature. Drag the dial, use the plus/minus
buttons or the arrow keys to change its target. Power and mode controls remain
available; updates from MQTT immediately refresh the widget. `water_heater` uses
the same dial for target temperature, displays current temperature and retains
its mode selector. All three dials mark the current measurement with a dot:
the arc is light below the lower value and darker between current and target
when the target is higher. Above the target the arc is gray; a current
measurement above the target is marked with a gray dot. The current marker is hidden when no measurement is known. In off mode, the
whole arc, target handle, current marker and selected off button are gray.
Cooling reverses the arc: gray below the target, dark blue from the target to
a higher current temperature, then light blue up to the maximum.
Both widgets respect the range and step of their slider
control definitions.

Action controls for `cover`, `valve`, `lock`, `alarm_control_panel`, `vacuum`
and `lawn_mower` use rounded buttons in a wrapping row. A green button reflects
the reported device state; clicking an action does not assume it succeeded.
Lock, Alarm Control Panel, Vacuum and Lawn Mower hide raw state strings; their selected buttons show
the reported state. The portal refreshes values after command completion as well
as on WebSocket updates. The main sketch simulates reported Lock/alarm/robot states;
hardware integrations must report the actual result with `setAppConfigStateValue`.
Sliders, selectors and custom-command inputs remain available below the row.

`binary_sensor` is displayed as a read-only status badge with a colored dot and
a localized Active/Inactive label. Missing measurements show Unknown state.
MQTT updates refresh the indicator immediately.

Together with the six basic controls, these cover the supported MQTT discovery entity
categories, including `device_automation` through `device_trigger`. Hardware
operations remain the application's responsibility. The built-in presets provide
common capabilities; advanced capabilities can be configured through `ha` and
`controls`. HA topic values can use `$state`, `$command` or `$command:<suffix>`;
these expand to the device's topics. Custom controls must match those options,
command suffixes and the declared state/default schema. Sensor metadata accepts
`unit_of_measurement`, `device_class`, `state_class` and `entity_category`.

Consecutive portal edits update the visible state immediately and coalesce into
the pending snapshot before flash writing begins.

### Persistence and callbacks

Editable extended fields default to durable storage (`persist: true`), so their
settings survive restart. Read-only telemetry and transient actions/events
default to RAM (`persist: false`) to avoid writing measurements to flash.
`setAppConfigValue` follows this policy for registered extended fields; an explicit
`persist: false` keeps a field volatile. This applies to basic form controls, extended controls, MQTT commands and `setAppConfigValue()`. A basic form containing both kinds saves only persistent fields; volatile changes remain in RAM. Forms containing only volatile fields do not start a storage transaction. Basic editable fields without `persist` retain their default durable behavior. `setAppConfigStateValue` always updates RAM only. Its optional third argument defaults
to `true` (publish changed state to MQTT). Pass `false` for local live updates
without queuing MQTT; use `queueAppConfigStatePublish(key)` to queue the latest value
through the cooperative publisher, even if unchanged. This returns queue success,
not broker confirmation. Periodic refresh and reconnect/get snapshots still apply;
set `Options::appStateIntervalMs=0` when managing your own refresh schedule. All
registered fields are read through `getAppConfigValue`.

```cpp
portal.setAppConfigStateValue("temperature", 22.5); // Telemetry: no flash write.
portal.onAppConfigCommand([](const String& field, const String& command,
                       const ArdJSON::JSONVar& value, ArdPortal::ChangeSource source) {
  // Accept/queue a nonblocking hardware action; return false if rejected.
  return true;
});
portal.emitAppConfigEvent("tag_reader", "tag-id"); // With MQTT enabled, connection required.
```

Actions require `onAppConfigCommand`. When MQTT is connected, accepted actions attempt to
queue a nonretained acceptance message containing `accepted`, `command` and `value`;
stateful entities also attempt to queue their reported state. Disconnection or a
full emission queue does not reject an action accepted by the callback.
Report actual hardware results with `setAppConfigStateValue`.
With MQTT enabled, events and action replies share an eight-message FIFO; emission
returns false when full or disconnected. Without MQTT, supported events update
local RAM state/revision only. `emitAppConfigEvent()` does not invoke the application
value-change callback. Events/actions are never retained or replayed periodically.
Binary console payloads are
summarized by byte count; they are not rendered as text.

See the official [MQTT discovery documentation](https://www.home-assistant.io/integrations/mqtt/)
and [MQTT climate documentation](https://www.home-assistant.io/integrations/climate.mqtt/).
Discovery tests use a simulated broker; physical device/HA interoperability still
requires testing with your installation. Generating/parsing JSON, callbacks and
existing core flash/TCP/TLS operations execute synchronously; network sends,
discovery refresh and storage work are scheduled incrementally by `loop()`.

## HA component mapping

| ArdPortal field | HA component |
| --- | --- |
| `slider` | `number` |
| `text` | `sensor` |
| `select` | `select` |
| `edit` | `text` |
| `switch`, `climate` | Same component name |
| `device_trigger` | `device_automation` |
| Other descriptor-based types | Matching component name |

The portal widget and the HA widget are separate UIs. A `light` advertises RGB
and brightness, so HA can show its native light color picker. It is not a
standalone HA `color` entity. A switch's `mdi:toggle-switch` icon does not change
HA's assumed-state behavior: an explicit `ha.optimistic:true` can still make HA
show two action buttons instead of one state toggle.

### Optional light color label — next source update

The working-tree update following 0.7.7 hides the label before the light color
swatch by default. `colorLabel` optionally restores a dedicated label and
`colorLabels` supplies translations. These additions are not in the 0.7.7 release
archive; use the next library source update that includes them.

```json
{"id":"backlight","type":"light","name":"Backlight","colorLabel":"Color","colorLabels":{"en":"Color","pl":"Kolor"}}
```

These properties affect only the portal, not the HA entity name.

![Sliders and a select in the DHT example](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/Demo8.png)

---

[Back to documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

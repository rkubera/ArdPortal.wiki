# light control

[Control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls) · [Documentation home](https://github.com/rkubera/ArdPortal/wiki/Home)

![Portal light control](https://raw.githubusercontent.com/wiki/rkubera/ArdPortal/assets/control-light.jpg)

**Minimal field JSON:**

```json
{
  "id": "backlight",
  "type": "light",
  "name": "Backlight"
}
```

**Full field JSON:**

```json
{
  "id": "backlight",
  "type": "light",
  "name": "Backlight",
  "default": {
    "state": "OFF",
    "brightness": 128,
    "color": {
      "r": 255,
      "g": 255,
      "b": 255
    },
    "color_mode": "rgb"
  },
  "controls": [
    {
      "key": "state",
      "type": "switch",
      "label": "ui_111",
      "command": "",
      "on": "ON",
      "off": "OFF"
    },
    {
      "key": "brightness",
      "type": "slider",
      "label": "ui_112",
      "command": "",
      "min": 0,
      "max": 255,
      "step": 1
    },
    {
      "key": "color",
      "type": "color",
      "label": "ui_113",
      "command": ""
    }
  ],
  "ha": {
    "schema": "json",
    "command_topic": "$command",
    "state_topic": "$state",
    "brightness": true,
    "supported_color_modes": [
      "rgb"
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
| `controls` | **Optional** | Omit to use the preset controls; supplying an array replaces them. |
| `ha` | **Optional** | Omit to use automatic HA discovery; supplied properties override defaults. |

¹ `name` can be replaced by `names`. Other shared optional properties are listed [in the catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls#required-and-optional-properties).


The control displays a power toggle, brightness slider (0–255, step 1) and a rounded
color swatch opening the browser color picker. Its preset uses RGB and JSON MQTT
commands. The default state is included in the definition below.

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

### Optional light color label — next source update

The working-tree update following 0.7.7 hides the label before the light color
swatch by default. `colorLabel` optionally restores a dedicated label and
`colorLabels` supplies translations. These additions are not in the 0.7.7 release
archive; use the next library source update that includes them.

```json
{"id":"backlight","type":"light","name":"Backlight","colorLabel":"Color","colorLabels":{"en":"Color","pl":"Kolor"}}
```

These properties affect only the portal, not the HA entity name.



[Back to control catalogue](https://github.com/rkubera/ArdPortal/wiki/Controls)

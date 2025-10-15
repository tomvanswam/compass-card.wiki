## Minimal config

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sun.sun
    indicator:
       image: circle
```

## Lovelace Examples

### Default

```yaml
type: custom:compass-card
header:
  title:
    value: Friend's location
indicator_sensors:
  - sensor: sensor.friends_direction
value_sensors:
  - sensor: sensor.friends_distance
```

[Issue #41](https://github.com/tomvanswam/compass-card/issues/41) shows an example how to calculate the distance/direction of your friend.

![Default](https://github.com/tomvanswam/compass-card/wiki/images/compass-card-outward.png?raw=true)

### Compass indicator `arrow_inward`

```yaml
type: custom:compass-card
header:
  title:
    value: Wind
indicator_sensors:
  - sensor: sensor.wind_dir
    indicator:
      image: arrow_inward
value_sensors:
  - sensor: sensor.wind_speed
```

![Default](https://github.com/tomvanswam/compass-card/wiki/images/compass-card-inward.png?raw=true)

### Compass indicator `circle`

```yaml
type: custom:compass-card
header:
  title:
    value: Sun
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: circle
value_sensors:
  - sensor: sun.sun
    attribute: elevation
```

![Default](https://github.com/tomvanswam/compass-card/wiki/images/compass-card-circle.png?raw=true)

### Compass `north indicator` and `direction offset`

Left image yaml:

```yaml
type: custom:compass-card
header:
  title:
    value: Sun
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: circle
value_sensors:
  - sensor: sun.sun
    attribute: elevation
compass:
  north:
    show: true
```

Right image yaml:

```yaml
type: custom:compass-card
header:
  title:
    value: Sun
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: circle
value_sensors:
  - sensor: sun.sun
    attribute: elevation
compass:
  north:
    show: true
    offset: 15
```

![Default](https://github.com/tomvanswam/compass-card/wiki/images/compass-card-north.png?raw=true)

### Compass `cardinal indicators` and `background`

```yaml
type: custom:compass-card
header:
  title:
    value: Sun
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: circle
value_sensors:
  - sensor: sun.sun
    attribute: elevation
compass:
  circle:
    background_image: /local/compass-card/home.png
    background_opacity: 0.5
  north:
    show: true
    offset: 30
  east:
    show: true
  west:
    show: true
  south:
    show: true
```

Store the background image in your `config/www/` folder (this maps to `/local/`)

![Default](https://github.com/tomvanswam/compass-card/wiki/images/compass-card-cardinals-background.png?raw=true)

## Options

| Name              | Type                                                           | Requirement  | Supported | Config                                                    | Description                                                                                                |
| ----------------- | -------------------------------------------------------------- | ------------ | --------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| compass           | [compass object](#compass-object)                              | **Optional** | v1.0.0    | See [compass object](#compass-object)                     | Compass settings                                                                                           |
| debug             | boolean                                                        | **Optional** | v1.0.0    | YAML                                                      | Show inflated configration & incorrect configured entities and attributes in browsers developers console   |
| header            | [header object](#header-object)                                | **Optional** | v1.0.0    | See [header object](#header-object)                       | Card header settings                                                                                       |
| indicator_sensors | Array of [indicator sensors object](#indicator-sensors-object) | **Required** | v1.0.0    | See [indicator sensors object](#indicator-sensors-object) | Entities to use as indicator on compass                                                                    |
| language          | [language](#language)                                          | **Optional** | v1.0.0    | Visual/YAML                                               | Show the abbreviation in the language configured in Home Assistant (default/empty), or configured language |
| tap_action        | [action config object](#action-config-object)                  | **Optional** | v1.0.0    | See [action config object](#action-config-object)         | Tap action settings (what happens when you click/touch the card)                                           |
| type              | string                                                         | **Required** | v0.0.1    | N.a.                                                      |                                                                                                            |
| value_sensors     | Array of [value sensors object](#value-sensor-objects)         | **Optional** | v1.0.0    | See [value sensors object](#value-sensors-object)         | Entities to show under the direction in compass                                                            |

### Header object

| Name  | Type                          | Requirement  | Supported | Config                            | Description                          |
| ----- | ----------------------------- | ------------ | --------- | --------------------------------- | ------------------------------------ |
| icon  | [icon object](#icon-object)   | **Optional** | v1.0.0    | See [icon object](#icon-object)   | Settings for the icon in the header  |
| title | [title object](#title-object) | **Optional** | v1.0.0    | See [title object](#title-object) | Settings for the title in the header |

### Title object

| Name          | Type                                          | Requirement  | Supported    | Config | Description                      |
| ------------- | --------------------------------------------- | ------------ | ------------ | ------ | -------------------------------- |
| color         | string                                        | **Optional** | v1.0.0       | YAML   | Color of object                  |
| dynamic_style | [dynamic style object](#dynamic-style-object) | **Optional** | v1.0.0 (WIP) | YAML   | Change style on entity values    |
| show          | boolean                                       | **Optional** | v1.0.0       | YAML   | Show object                      |
| value         | string                                        | **Optional** | v1.0.0       | YAML   | Title to show in the card header |

### Icon object

| Name          | Type                                          | Requirement  | Supported    | Config | Description                   |
| ------------- | --------------------------------------------- | ------------ | ------------ | ------ | ----------------------------- |
| color         | string                                        | **Optional** | v1.0.0       | YAML   | Color of object               |
| dynamic_style | [dynamic style object](#dynamic-style-object) | **Optional** | v1.0.0 (WIP) | YAML   | Change style on entity values |
| show          | boolean                                       | **Optional** | v1.0.0       | YAML   | Show object                   |
| value         | string                                        | **Optional** | v1.0.0       | YAML   | Icon show in the card header  |

### Compass object

| Name   | Type                                    | Requirement  | Supported | Config                              | Description                                       |
| ------ | --------------------------------------- | ------------ | --------- | ----------------------------------- | ------------------------------------------------- |
| circle | [circle object](#circle-object)         | **Optional** | v1.0.0    | See [circle object](#circle-object) | Settings for the compass circle                   |
| east   | [properties object](#properties-object) | **Optional** | v1.2.0    | YAML                                | Settings for the east indicator (default hidden)  |
| north  | [north object](#north-object)           | **Optional** | v1.0.0    | See [north object](#north-object)   | Settings for the north indicator (default hidden) |
| south  | [properties object](#properties-object) | **Optional** | v1.2.0    | YAML                                | Settings for the south indicator (default hidden) |
| west   | [properties object](#properties-object) | **Optional** | v1.2.0    | YAML                                | Settings for the west indicator (default hidden)  |

### North object

| Name          | Type                                          | Requirement  | Supported    | Config | Description                                                                        |
| ------------- | --------------------------------------------- | ------------ | ------------ | ------ | ---------------------------------------------------------------------------------- |
| color         | string                                        | **Optional** | v1.0.0       | YAML   | Color of object                                                                    |
| dynamic_style | [dynamic style object](#dynamic-style-object) | **Optional** | v1.0.0 (WIP) | YAML   | Change style on entity values                                                      |
| offset        | string                                        | **Optional** | v1.0.0       | YAML   | Value to offset the indicator display with.<br />(E.g. to create a relative north) |
| show          | boolean                                       | **Optional** | v1.0.0       | YAML   | Show object                                                                        |

### Circle object

| Name               | Type                                                    | Requirement  | Supported | Config | Description                                                                                                                                                                                                                           |
| ------------------ | ------------------------------------------------------- | ------------ | --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| background_image   | string                                                  | **Optional** | v1.2.0    | YAML   | URL of image to show in the background of the circle (use square image of preferably 126px by 126px). See [Home Assistant documentation](https://www.home-assistant.io/integrations/http#hosting-files) for info about hosting files. |
| background_opacity | number                                                  | **Optional** | v1.2.0    | YAML   | Opacity of the background image 1 = 100% visible, 0.5 = 50% half visible, 0 = fully hidden, anything between 0 and 1 will do.                                                                                                         |
| color              | string                                                  | **Optional** | v1.0.0    | YAML   | Color of object                                                                                                                                                                                                                       |
| dynamic_style      | Array of [dynamic style objects](#dynamic-style-object) | **Optional** | v1.0.0    | YAML   | Change style on entity values                                                                                                                                                                                                         |
| offset_background  | boolean                                                 | **Optional** | v1.2.0    | YAML   | If `true` then image rotates with north offset (default), if `false` then image does not rotate with north offset                                                                                                                     |
| show               | boolean                                                 | **Optional** | v1.0.0    | YAML   | Show object                                                                                                                                                                                                                           |
| stroke_width       | number                                                  | **optional** | v3.0.0    | YAML   | Width of the circle in pixels (default 2)                                                                                                                                                                                             |

### Indicator Sensors object

| Name               | Type                                    | Requirement  | Supported | Config                                    | Description                                                                                                   |
| ------------------ | --------------------------------------- | ------------ | --------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| attribute          | string                                  | **Optional** | v1.0.0    | YAML                                      | Attribute of sensor to read value from instead of entity state                                                |
| decimals           | number                                  | **Optional** | v1.0.0    | YAML                                      | Decimals to show the value in, default 0                                                                      |
| indicator          | [indicator object](#indicator-object)   | **Optional** | v1.0.0    | See [indicator object](#indicator-object) | Settings for displaying the state as indicator                                                                |
| sensor             | string                                  | **Required** | v1.0.0    | First visual, others YAML                 | Entity to read state from                                                                                     |
| state_abbreviation | [properties object](#properties-object) | **Optional** | v1.0.0    | YAML                                      | Settings for displaying the state abbreviation                                                                |
| state_units        | [properties object](#properties-object) | **Optional** | v1.0.0    | YAML                                      | Settings for displaying the state units                                                                       |
| state_value        | [properties object](#properties-object) | **Optional** | v1.0.0    | YAML                                      | Settings for displaying the state value                                                                       |
| units              | string                                  | **Optional** | v1.0.0    | YAML                                      | Units of measurement to display, default for entity, units of measurement of entity, default for attribute '' |

### Value Sensors object

| Name        | Type                                    | Requirement  | Supported | Config                    | Description                                                                                                   |
| ----------- | --------------------------------------- | ------------ | --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| attribute   | string                                  | **Optional** | v1.0.0    | YAML                      | Attribute of sensor to read value from instead of entity state                                                |
| decimals    | number                                  | **Optional** | v1.0.0    | YAML                      | Decimals to show the value in, default 0                                                                      |
| sensor      | string                                  | **Required** | v1.0.0    | First visual, others YAML | Entity to read state from                                                                                     |
| state_units | [properties object](#properties-object) | **Optional** | v1.0.0    | YAML                      | Settings for displaying the state units                                                                       |
| state_value | [properties object](#properties-object) | **Optional** | v1.0.0    | YAML                      | Settings for displaying the state value                                                                       |
| units       | string                                  | **Optional** | v1.0.0    | YAML                      | Units of measurement to display, default for entity, units of measurement of entity, default for attribute '' |

### Indicator object

| Name     | Type       | Requirement      | Supported                    | Config                        | Description                                                                                                                                              |
| -------- | ---------- | ---------------- | ---------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ~~type~~ | ~~string~~ | ~~**Optional**~~ | ~~v1.0.0~~ removed in v3.0.0 | ~~First visual, others YAML~~ | ~~One of `arrow_outward` (default), `arrow_inward`, `circle`, the shape of the indicator~~ When upgrading to v3.0.0, change the `type` key to `image`    |
| image    | string     | **Optional**     | v3.0.0                       | First visual, others YAML     | One of `arrow_outward` (default), `arrow_inward`, `circle`, any `mdi:` icon, or any url with an svg or png image this will be the shape of the indicator |
| size     | number     | **Optional**     | v3.0.0                       | YAML                          | Size of indicator in pixels, only for mdi icon and image, not for native indicators (default=19)                                                         |
| radius   | number     | **Optional**     | v3.0.0                       | YAML                          | 0 to 90, distance to the center of the compass to the indicator (default=70)                                                                             |

#### Indicator object examples

Card with an mdi icon, a locally hosted svg (place image in www folder inside Home Assistant config folder).

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: input_number.wind_direction_1
    indicator:
      image: /local/images/person.png
      size: 30
      radius: 90
  - sensor: input_text.wind_direction_2
    indicator:
      image: /local/images/cloud-bolt-solid-full.svg
      size: 20
      radius: 50
  - sensor: input_text.wind_direction_2
    indicator:
      image: mdi:weather-sunset-down
      size: 10
      radius: 80
      color: "#ff00ff"
value_sensors:
  - sensor: input_number.wind_speed
  - sensor: sun.sun
    attribute: azimuth
    units: degrees
  - sensor: sun.sun
    attribute: elevation
    units: degrees
```

![largest](images/sections-12x8.png)

### Properties object

| Name          | Type                                                    | Requirement  | Supported | Config | Description                   |
| ------------- | ------------------------------------------------------- | ------------ | --------- | ------ | ----------------------------- |
| color         | string                                                  | **Optional** | v1.0.0    | YAML   | Color of object               |
| dynamic_style | Array of [dynamic style objects](#dynamic-style-object) | **Optional** | v1.0.0    | YAML   | Change style on entity values |
| show          | boolean                                                 | **Optional** | v1.0.0    | YAML   | Show object                   |

### Dynamic Style object

| Name      | Type                                              | Requirement  | Supported | Config | Description                                                                                                                                               |
| --------- | ------------------------------------------------- | ------------ | --------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| attribute | string                                            | **Optional** | v1.0.0    | YAML   | Attribute of sensor to read value from to change style                                                                                                    |
| bands     | Array of [style band objects](#style-band-object) | **Required** | v1.0.0    | YAML   | Styles to use from a certain value (values below the lowest configured value will display as the parent [properties object](#properties-object) settings) |
| sensor    | string                                            | **Optional** | v1.0.0    | YAML   | Entity to listen to read value from style                                                                                                                 |

### Style band object

| Name             | Type    | Requirement  | Supported | Config | Description                                                                                                                                                                                                                           |
| ---------------- | ------- | ------------ | --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| background_image | string  | **Optional** | v2.1.0    | YAML   | URL of image to show in the background of the circle (use square image of preferably 126px by 126px). See [Home Assistant documentation](https://www.home-assistant.io/integrations/http#hosting-files) for info about hosting files. |
| color            | string  | **Optional** | v1.0.0    | YAML   | Color of object                                                                                                                                                                                                                       |
| from_value       | string  | **Required** | v1.0.0    | YAML   | Value from which upward this bands settings are used to display the parent object with                                                                                                                                                |
| show             | boolean | **Optional** | v1.0.0    | YAML   | Show object                                                                                                                                                                                                                           |

#### Dynamic Style & Style band example

For a card that

- Displays indicator for the suns azimuth
- Changes color of the icon, compass and north indicator depending on the current UV Index
- Hide sun indicator when elevation is below horizon

Use the following configuration

```yaml
type: 'custom:compass-card'
header:
  title:
    value: Sun
  icon:
    color: green # default color (for state is less than the lowest dynamic_style.bands.from_value)
    dynamic_style:
      sensor: sensor.uvi
      bands:
        - from_value: 3
          color: yellow
        - from_value: 6
          color: orange
        - from_value: 8
          color: red
        - from_value: 11
          color: purple
indicator_sensors:
  - sensor: sun.sun
    attribute: azimuth
    indicator:
      image: circle
      color: orange
      show: false # default visibility (for state is less than the lowest dynamic_style.bands.from_value)
      dynamic_style:
        sensor: sun.sun
        attribute: elevation
        bands:
          - from_value: 0
            show: true
value_sensors:
  - sensor: sun.sun
    attribute: elevation
    decimals: 1
compass:
  north:
    show: true
    color: green # default color (for state is less than the lowest dynamic_style.bands.from_value)
    dynamic_style:
      sensor: sensor.uvi
      bands:
        - from_value: 3
          color: yellow
        - from_value: 6
          color: orange
        - from_value: 8
          color: red
        - from_value: 11
          color: purple
  circle:
    color: green # default color (for state is less than the lowest dynamic_style.bands.from_value)
    dynamic_style:
      sensor: sensor.uvi
      bands:
        - from_value: 3
          color: yellow
        - from_value: 6
          color: orange
        - from_value: 8
          color: red
        - from_value: 11
          color: purple
```

### Action Config object

| Name            | Type                | Requirement                                  | Default                             | Supported | Config    | Description                                                                                                                                                                                         |
| --------------- | ------------------- | -------------------------------------------- | ----------------------------------- | --------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| action          | list item           | **Optional**                                 | `more-info`                         | v0.4.0    | YAML only | Type of action to launch when clicking/touching the card:<br />`more-info`<br />`navigate`<br />`url`<br/>`call-service`                                                                            |
| entity          | string              | **Optional** for action `more-info`          | `entity` used for compass direction | v0.4.0    | YAML only | Entity to show the `more-info` of. When empty the compass direction `more-info` is shown                                                                                                            |
| navigation_path | string              | **Required** for action `navigate`           |                                     | v0.4.0    | YAML only | Path to navigate to, has to be on the same host as the card is. E.g. `/logbook`, `/config/dashboard` or `lovelace/default_view`                                                                     |
| new_tab         | boolean             | **Optional** for action `url` and `navigate` | `true`                              | v0.4.1    | YAML only | Open url or navigate in new tab/window                                                                                                                                                              |
| service         | string              | **Required** for action `call-service`       |                                     | v0.4.0    | YAML only | Home Assistant service to call, see `Developer Tools -> Services` what services are available, e.g. `light.turn_on`                                                                                 |
| service_data    | string, json format | **Optional** for action `call-service`       |                                     | v0.4.0    | YAML only | Service data to send, see `Developer Tools -> Services` what data specific services need.<br/>Needs to be a string in json format e.g. `{"entity_id": "light.kitchen", "rgb_color": [255,100,100]}` |
| url             | string              | **Required** for action `url`                |                                     | v0.4.0    | YAML only | Url to navigate to, can be any valid webpage                                                                                                                                                        |

#### Action config examples

##### More Info

Open the more info of a person entity when clicking/touching the card

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.friends_direction
value_sensors:
  - sensor: sensor.friends_distance
tap_action:
  entity: person.friend
```

##### Navigate

Open the Home Assistant map page when clicking/touching the card

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.friends_direction
value_sensors:
  - sensor: sensor.friends_distance
tap_action:
  action: navigate
  navigation_path: /map
```

##### Url

Open Google Maps when clicking/touching the card

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.friends_direction
value_sensors:
  - sensor: sensor.friends_distance
tap_action:
  action: url
  url: https://www.google.nl/maps
```

##### Call Service

Send notification when clicking/touching the card

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.friends_direction
value_sensors:
  - sensor: sensor.friends_distance
tap_action:
  action: call-service
  service: notify.notify
  service_data: '{"message": "Hey Im watching you.", "title": "Message from your best friend"}'
```

### Sizing

Depending on the type of layout it is possible to set the size of the card.

The compass with indicators will autosize:

* Shrink or expand to fill the size of the card
* Shrink when a header is present
* Shrink when indicators (mdi or svg/png) are configured to be outside of the normal compass size.  

The values inside the compass **will not autosize** nor will this be added in future updates. 
Use [lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) to style the values.  
All values have been assigned specific css classes to be able to uniquely identify the values.

#### Sections layout

Use the layout tab of the card to set the size.

* 12*3 (default)
  * ![12x3](images/sections-12x3.png)

* 12*4
  * ![12x4](images/sections-12x4.png)

* 3*6
  * ![3x6](images/sections-3x6.png)

* 2*3
  * ![2x3](images/sections-2x3.png)

* 12*8
  * ![12x8](images/sections-12x8.png)

#### Masonry layout

* Largest
  * Place the card in a `1` column grid card, enabling `Render cards as squares`
  * ![largest](images/masonry-largest.png)
* Normal size
  * Place the card like normal
  * ![normal](images/masonry-normal.png)
* Smaller
  * Place the card in a `2` column grid card, enabling `Render cards as squares`
  * ![smaller](images/masonry-smaller.png)
* Smallest 
  * Place the card in a `3` column grid card, enabling `Render cards as squares`
  * ![smallest](images/masonry-smallest.png)


### Language

The following languages are supported:

| Language    | Yaml value | Supported  | Translated by                                                                           |
| ----------- | ---------- | ---------- | --------------------------------------------------------------------------------------- |
| Bulgarian   | `bg`       | v1.4.0     | [@Saentist](https://github.com/Saentist)                                                |
| Catalan     | `ca`       | v1.6.0     | [@joan-mb](https://github.com/joan-mb)                                                  |
| Czech       | `cz`       | v0.4.0     | [@woodcat64](https://github.com/Woodcat64)                                              |
| Danish      | `da`       | v1.3.0     | [@DurgNomis-drol](https://github.com/DurgNomis-drol)                                    |
| Dutch       | `nl`       | v0.3.0     | [@tomvanswam](https://github.com/tomvanswam)                                            |
| English     | `en`       | v0.3.0     | [@tomvanswam](https://github.com/tomvanswam)                                            |
| French      | `fr`       | v0.3.1     | [@andilge](https://github.com/andilge)                                                  |
| German      | `de`       | v0.3.0     | [@rainer-geiger](https://github.com/rainer-geiger)                                      |
| Hungarian   | `hu`       | v1.0.0     | [@bboti86](https://github.com/bboti86)                                                  |
| Icelandic   | `is`       | v1.5.0     | [@halliiav](https://github.com/halliiav)                                                |
| Italian     | `it`       | v0.3.0     | [@matteofranceschini](https://github.com/matteofranceschini)                            |
| Norwegian   | `no`       | v0.3.1     | [@hwikene](https://github.com/hwikene)                                                  |
| Polish      | `pl`       | v0.3.2     | [@porebas](https://github.com/porebas)                                                  |
| Portugese   | `pt`       | v0.3.1     | [@andilge](https://github.com/andilge)                                                  |
| Russian     | `ru`       | v0.4.0     | [@artemyevav](https://github.com/artemyevav)                                            |
| Slovak      | `sk`       | v2.0.2     | [@misa1515 ](https://github.com/misa1515)                                               |
| Slovenian   | `sl`       | v1.2.0     | [@thehijacker](https://github.com/thehijacker)                                          |
| Spanish     | `es`       | v0.3.1     | [@andilge](https://github.com/andilge)                                                  |
| Swedish     | `sv`       | v2.0.0     | [@Boris65](https://github.com/Boris65) and [@nickrout](https://github.com/nickrout)     |
| ~~Swedish~~ | ~~`se`~~   | ~~v1.5.0~~ | ~~[@Boris65](https://github.com/Boris65) and [@nickrout](https://github.com/nickrout)~~ |

Pick the language in the visual editor, or add it to yaml config.

Example for Portugese abbreviations (regardless of Home Assistant language setting):

```yaml
type: custom:compass-card
indicator_sensors:
  - sensor: sensor.friends_direction
    indicator:
      image: mdi:person
value_sensors:
  - sensor: sensor.friends_distance
language: pt
```

### More YAML examples

See the [issues with the `config how-to` label](https://github.com/tomvanswam/compass-card/issues?q=label%3A%22config+how-to%22) for more configuration examples.